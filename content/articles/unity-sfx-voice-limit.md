---
title: Unityで効果音の同時再生数を制限する方法｜同じ音の重なりによる音割れを抑える
description: Unityで同じ効果音がPlayOneShotで何十回も重なり、うるさくなったり音割れしたりするのを抑える方法を解説します。Max Real Voices・priority・AudioMixerとの違いを比較表で整理し、クリップごとの同時発音数と最短再生間隔を制限するC#コンポーネントを紹介します。
slug: unity-sfx-voice-limit
order: 11
published: 2026-12-09
updated: 2026-12-09
---

弾の連射、コインの大量取得、敵のまとめての爆発。こうした場面では、同じ効果音がほぼ同時に何十回も鳴ります。重なるとうるさく聞こえ、音割れの原因になることもあります。

この記事では、まずUnityにある「上限」の仕組みを整理します。そのうえで、**同じクリップを同時に何個まで鳴らすか**と、**前回から何秒空ければ鳴らすか**を制限する小さなコンポーネントを作ります。

※Unity 6（6000.0）の公式ドキュメントで確認した内容です。

## なぜ同じ効果音が重なるのか

効果音を鳴らすときによく使う `AudioSource.PlayOneShot` は、すでに鳴っている音を止めません。公式のスクリプトリファレンスにも、PlayOneShot や Play で再生中のクリップは取り消されない、と書かれています。

```csharp
public void PlayOneShot(AudioClip clip, float volumeScale = 1.0F);
```

1つの AudioSource で複数の音を鳴らすための仕組みなので、これ自体は正しい動作です。ただし、1フレームに何度も呼べば、呼んだ回数だけ同じ音が重なります。

なお、第2引数の `volumeScale` は音量の倍率です。負の値は自動で0になり、1より大きい値はクリッピング（音割れ）の原因になりうるとされています。重なりを音量で補おうとして1より大きくするのは避けましょう。

## Unityにある「上限」の仕組みを整理する

「同時に鳴る数を減らしたい」と思って探すと、次の設定が見つかります。どれも役に立つ設定ですが、**「同じ音を何個まで」という制御ではありません**。

### Max Real Voices と Max Virtual Voices

Edit > Project Settings の Audio カテゴリにある設定です（Unity 6.0 のマニュアルの記載）。

- **Max Real Voices**：同時に鳴らせる実ボイスの数です。毎フレーム、最も大きい音が選ばれます。
- **Max Virtual Voices**：オーディオシステムが管理する仮想ボイスの数です。ゲームが鳴らすボイスの数より常に大きくしておく必要があり、そうでないとコンソールに警告が出ます。スクリプトリファレンス（`AudioConfiguration.numVirtualVoices`）には、この上限を超えると音は単に再生されなくなる、とあります。

どちらもゲーム**全体**の上限で、クリップごとに「この音は何個まで」と指定する設定ではありません。

### AudioSource.priority

AudioSource の優先度です（`public int priority;`）。0が最も優先度が高く、Inspector の Priority の既定値は128です。マニュアルでは、音楽のトラックには0を使うと、ときどき入れ替えられてしまうのを防げる、と案内されています。

スクリプトリファレンスによると、再生中の AudioSource がハードウェアのチャンネル数より多いとき、Unity は優先度（と聞こえやすさ）が最も低いものから仮想化します。なお、WebGL ではチャンネル数の上限がないため、この設定は効きません。

### AudioMixer

AudioMixer は、AudioSource の出力をグループごとにまとめて音量を調整したり、エフェクトをかけたりする仕組みです。グループの作り方は[Unity AudioMixerの使い方](../unity-audiomixer/)で説明しています。

- **SEグループの音量**：効果音全体の音量を下げられます。
- **Duck Volume**：Send から送られた信号を使ってサイドチェーン・コンプレッションを行うエフェクトです。「ボイスが鳴っている間はBGMを下げる」のように、あるカテゴリが鳴ったときに別のカテゴリを下げるダッキングに使います。

どちらも「鳴っている音の大きさ」を扱うもので、重なっている音の**数**は減りません。

### Audio Compressor Effect

Unity 6.0 のマニュアルには、オーディオ信号のダイナミックレンジを圧縮して、大きな音を下げ、小さな音を持ち上げる「Audio Compressor Effect」も載っています。これも音の大きさを扱うもので、重なっている音の数は減りません。

## 同じクリップの同時発音数を制限するコンポーネント

そこで、鳴らす前に「このクリップはいま何個鳴っているか」「前回から十分な時間が空いたか」を確認する仕組みを自分で作ります。

### 仕組み

- クリップごとに、PlayOneShot で鳴らした**再生開始時刻**を記録します。
- 「開始からの経過時間が `clip.length`（クリップの長さ、秒）未満のもの」を、まだ鳴っているものとして数えます。
- 時刻には `Time.unscaledTime` を使います。timeScale に依存しない時刻なので、timeScale を変えてポーズやスロー演出をしても、判定がその影響を受けません。

`AudioSource.isPlaying` で数えないのは、PlayOneShot で鳴らした音が isPlaying に反映されるかを公式ドキュメントで確認できなかったためです。開始時刻と長さだけで数えれば、その点に左右されません。

### コード

```csharp
using System.Collections.Generic;
using UnityEngine;

// 同じクリップの同時発音数と最短再生間隔を制限して、PlayOneShot で鳴らす
public class SfxVoiceLimiter : MonoBehaviour
{
    [SerializeField] AudioSource source;

    // 同じクリップを同時に鳴らせる最大数
    [SerializeField] int maxVoicesPerClip = 3;

    // 同じクリップを前回から何秒空ければ鳴らすか
    [SerializeField] float minInterval = 0.04f;

    // クリップごとの再生開始時刻（Time.unscaledTime）
    readonly Dictionary<AudioClip, List<float>> startTimes = new Dictionary<AudioClip, List<float>>();

    // 鳴らせたら true、制限で鳴らさなかったら false を返す
    public bool Play(AudioClip clip, float volumeScale = 1f)
    {
        if (clip == null || source == null)
        {
            return false;
        }

        float now = Time.unscaledTime;

        if (!startTimes.TryGetValue(clip, out List<float> starts))
        {
            starts = new List<float>();
            startTimes.Add(clip, starts);
        }

        // 開始から clip.length 秒以上たったものは「鳴り終わった」とみなして外す
        float length = clip.length;
        starts.RemoveAll(t => now - t >= length);

        // 前回の再生から minInterval 秒たっていなければ鳴らさない
        if (starts.Count > 0 && now - starts[starts.Count - 1] < minInterval)
        {
            return false;
        }

        // すでに上限の数だけ鳴っていれば鳴らさない
        if (starts.Count >= maxVoicesPerClip)
        {
            return false;
        }

        source.PlayOneShot(clip, volumeScale);
        starts.Add(now);
        return true;
    }
}
```

`maxVoicesPerClip` は1以上、`minInterval` は0以上の値を入れてください。`minInterval` を0にすると間隔の制限はなくなり、同時発音数の制限だけが働きます。

**注意：** AudioSource の pitch を変えない前提で作っています。pitch を変えたときに実際の再生時間が `clip.length` とずれるかは、公式ドキュメントで確認できませんでした。pitch を変えて鳴らす場合は、数え方がずれる可能性があります。

### 使い方

1. 効果音用の GameObject に AudioSource と SfxVoiceLimiter を付けます。
2. SfxVoiceLimiter の Source に、その AudioSource を設定します。
3. AudioMixer を使っている場合は、AudioSource の Output を SE グループにしておきます。
4. 効果音を鳴らすスクリプトから、PlayOneShot の代わりに `Play` を呼びます。

```csharp
using UnityEngine;

public class Shooter : MonoBehaviour
{
    [SerializeField] SfxVoiceLimiter sfx;
    [SerializeField] AudioClip shotClip;

    public void Fire()
    {
        // 弾を出す処理のあとで呼ぶ
        sfx.Play(shotClip);
    }
}
```

制限はこのコンポーネントを通して鳴らした音だけが対象です。同じクリップを別の AudioSource から直接 PlayOneShot で鳴らすと、その分は数えられません。よく重なる効果音は、1つの SfxVoiceLimiter にまとめて通すと管理しやすくなります。

### どれくらい減るかの計算例

60fps で毎フレーム（1/60秒ごと）`Play` が呼ばれ続けた場合を、1秒間（60フレーム）で計算します。クリップの長さは0.32秒とします。

| 設定 | 1秒間に鳴る回数 | 同時に鳴る最大数 |
| --- | --- | --- |
| 制限なし（毎回 PlayOneShot） | 60回 | 20個 |
| 最短間隔 0.04秒だけ | 20回 | 7個 |
| 最短間隔 0.04秒＋最大3個 | 9回 | 3個 |

- 最短間隔0.04秒の場合、2フレーム後（約0.033秒）はまだ間隔が足りず、3フレーム後（0.05秒）に鳴ります。そのため3フレームに1回、1秒で20回です。
- 最大3個を加えると、0・3・6フレーム目で3個に達し、最初の音が鳴り終わる（0.32秒以上たつ）20フレーム目まで鳴りません。これを繰り返すので、0・3・6・20・23・26・40・43・46フレーム目の9回になります。

フレームの間隔が実際にはぶれることもあるので、目安として見てください。表の0.04秒・3個・0.32秒は計算用の例です。最大数と間隔は、効果音ごとに耳で確かめて決めてください。筆者のおすすめの出発点は、連射音なら最大3〜4個、最短間隔は0.03〜0.05秒あたりです。

## 対策の比較表

| 対策 | 何を制御するか | 同じ音の重なりに効くか | 注意点 |
| --- | --- | --- | --- |
| クリップ単位の制限（この記事のコンポーネント） | 同じクリップの同時発音数と最短再生間隔 | 効く（数そのものを減らす） | 自作が必要。制限で鳴らさなかった分は捨てる |
| Max Real Voices | ゲーム全体で同時に鳴らせる実ボイスの数 | 直接は効かない | 毎フレーム最も大きい音が選ばれる |
| Max Virtual Voices | オーディオシステムが管理するボイスの数 | 直接は効かない | ゲームが鳴らす数より大きくしておく。超えた音は再生されない |
| AudioSource.priority | ハードウェアのチャンネルが足りないときの仮想化の順番（優先度と聞こえやすさが低いものから） | 直接は効かない | 0が最優先、既定128。WebGL では効かない |
| SEグループの音量（AudioMixer） | 効果音全体の音量 | 数は減らない | ほかの効果音も一緒に小さくなる |
| Duck Volume（AudioMixer） | あるカテゴリが鳴ったとき、別のカテゴリを下げる | 数は減らない | Send から信号を送らないと働かない |
| Audio Compressor Effect | 大きな音を下げ、小さな音を持ち上げる | 数は減らない | 音の大きさの差そのものが小さくなる |

同じ音の重なりには、まずクリップ単位の制限で数を減らすのが直接的です。そのうえで、全体の音量やダッキングを AudioMixer で整えると、役割を分けて考えられます。

## まとめ

- PlayOneShot は前の音を止めないので、呼んだ回数だけ同じ音が重なります。
- Max Real Voices・Max Virtual Voices・priority は全体や AudioSource 単位の仕組みで、「同じ音を何個まで」という制御ではありません。
- クリップごとに再生開始時刻を記録し、`clip.length` と `Time.unscaledTime` で数えると、同時発音数と最短間隔を制限できます。

AudioMixer の基本は[Unity AudioMixerの使い方](../unity-audiomixer/)、音量スライダーとdBの変換は[Unityの音量をdBに変換する方法](../unity-volume-db/)で説明しています。

[[itch]]
