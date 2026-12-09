---
title: Godot 4のAudioStreamRandomizerで足音を自然にする方法｜ピッチ・音量の揺らし方と地面ごとの切り替え
description: Godot 4のAudioStreamRandomizerで、同じ足音の繰り返しが機械的に聞こえる問題を解決する方法を解説します。playback_modeの比較表、random_pitchの倍率範囲の早見表、TimerやAnimationPlayerで歩行に合わせて鳴らすGDScript、地面の種類ごとの切り替えまで。
slug: godot-footstep-randomizer
order: 12
published: 2026-12-09
updated: 2026-12-09
---

足音を毎回同じ音で `play()` すると、マシンガンのように機械的に聞こえがちです。Godot 4 には、複数の音から選び、ピッチと音量を少しずつ揺らしてくれる「AudioStreamRandomizer」というリソースがあります。

この記事では、AudioStreamRandomizer の設定、再生モードの違い、`random_pitch` に入れた値でどれくらい揺れるか、歩行に合わせて鳴らすコードを順に説明します。

※Godot 4.7 の公式ドキュメントで確認した内容です。AudioStreamPlayer の基本的な鳴らし方は[Godot 4で効果音を鳴らす方法](../godot-sound/)を参照してください。

## AudioStreamRandomizer とは

AudioStreamRandomizer は、音声ストリームのプール（候補の集まり）をまとめ、ピッチと音量を変化させるリソースです。再生のたびに、再生モードに応じてプールから1つ選び、ランダムなピッチと音量の変化をかけて鳴らします。

AudioStream の一種なので、AudioStreamPlayer2D などの `stream` にそのまま設定できます。

## エディタでの設定手順

ここでは2Dゲームを例に、AudioStreamPlayer2D を使います。

1. プレイヤーキャラクターの子に AudioStreamPlayer2D を追加し、名前を「FootstepPlayer」にします。
2. FootstepPlayer の Stream に AudioStreamRandomizer を設定します。
3. AudioStreamRandomizer を開き、ストリームの数（`streams_count`）を足音の数だけ増やします。
4. 各要素の Stream に足音のファイルを入れます。
5. 必要なら各要素の Weight（重み。既定値1.0）を変えます。値が大きいほど、ランダム系のモードで選ばれやすくなります。
6. Playback Mode、Random Pitch、Random Volume Offset Db を設定します（次の節で説明します）。

プールに音が1つしかないと、どのモードでも常に同じ音が鳴ります。足音は少なくとも2つ以上用意しましょう。

## playback_mode の比較

`playback_mode` は、次にどのストリームを鳴らすかを決めるプロパティです。既定値は0（PLAYBACK_RANDOM_NO_REPEATS）です。

| モード | 値 | 選び方 | 足音に向くか（筆者の評価） |
| --- | --- | --- | --- |
| PLAYBACK_RANDOM_NO_REPEATS | 0（既定） | 重みに従ってランダムに選ぶ。ただし、できる限り同じ音を2回続けて鳴らさない | 向く。同じ音の連続が避けられる |
| PLAYBACK_RANDOM | 1 | 各ストリームの重みに従ってランダムに選ぶ | 使える。ただし同じ音が続くことがある |
| PLAYBACK_SEQUENTIAL | 2 | プールに並んだ順に鳴らす | 規則的な繰り返しになる。順番が決まった音向き |

足音には、既定の PLAYBACK_RANDOM_NO_REPEATS がそのまま使いやすいです。公式の説明は「できる限り」なので、必ず避けられるとは限りません。

## random_pitch でどれくらい揺れるか

Godot 4.7 のリファレンスでは、`random_pitch`（既定値1.0）は「ランダムなピッチ変化の最大の周波数倍率」と説明されています。ピッチは **1.0 / random_pitch から random_pitch の範囲**でランダムに選ばれます。1.0なら変化なし、2.0なら倍から半分の間です。

この式で計算した早見表です。

| random_pitch | 最も低いとき（1 / random_pitch） | 最も高いとき（random_pitch） |
| --- | --- | --- |
| 1.0 | 1.000 | 1.000（変化なし） |
| 1.03 | 0.971 | 1.030 |
| 1.05 | 0.952 | 1.050 |
| 1.1 | 0.909 | 1.100 |
| 1.2 | 0.833 | 1.200 |
| 2.0 | 0.500 | 2.000（倍から半分） |

範囲の下限は「1から引いた値」ではなく「割った値」なので、上下で幅が少し違います。たとえば[Godot 4で効果音を鳴らす方法](../godot-sound/)では `randf_range(0.92, 1.08)` でピッチを変えていますが、random_pitch を1.08にした場合の範囲は約0.926〜1.08になります。範囲の中でどのような分布で選ばれるかは、ドキュメントには書かれていません。

なお、Godot 4.5 のリファレンスでは random_pitch の説明が「ピッチ変化の強さ。1で変化なし」だけで、この範囲の記述はありません。Godot 4.5 を使っている場合は、説明が異なるので、お使いのバージョンのドキュメントで確認してください。

`random_pitch` を設定すると、半音単位の幅を表す `random_pitch_semitones`（既定値0.0）も合わせて設定されます。逆に `random_pitch_semitones` を設定すると `random_pitch` も設定されます。どちらか片方だけ使えば十分です。

## random_volume_offset_db の設定

`random_volume_offset_db`（既定値0.0）は、音量をランダムに上げ下げする幅です。音量はこの値までの範囲で上下し、たとえば3.0なら -3.0 dB〜+3.0 dB の間になります。0.0なら変化なしです。

公式ドキュメントには、足音に向く値の目安はありません。筆者のおすすめの出発点は次のとおりです。

| プロパティ | 筆者のおすすめの出発点 | 範囲（公式の説明から計算） |
| --- | --- | --- |
| random_pitch | 1.05 | 約0.952〜1.05倍 |
| random_volume_offset_db | 2.0 | -2.0 dB〜+2.0 dB |

ここから、ゲームの中で実際に歩かせて耳で調整してください。

## 歩行に合わせて鳴らす（Timer を使う）

一定のリズムで歩くゲームなら、Timer で一定間隔に鳴らすのが簡単です。

FootstepPlayer の隣に Timer を追加し、名前を「StepTimer」にします。Timer の `one_shot` は既定で false なので、`start()` 後は `timeout` のたびに自動で再スタートします。

次のスクリプトは、FootstepPlayer と StepTimer の親ノード（プレイヤー）に付ける例です。プレイヤーにすでにスクリプトがある場合は、extends の行は既存のままにして、変数と関数だけを追記してください（以降のスクリプトも同じです）。

```gdscript
extends Node2D

@onready var footstep_player: AudioStreamPlayer2D = $FootstepPlayer
@onready var step_timer: Timer = $StepTimer

func _ready() -> void:
    step_timer.wait_time = 0.35  # 足音の間隔（秒）。歩く速さに合わせて調整する
    step_timer.timeout.connect(_on_step_timer_timeout)

# 移動の処理から、歩いているかどうかを渡す
func set_walking(walking: bool) -> void:
    if walking and step_timer.is_stopped():
        footstep_player.play()
        step_timer.start()
    elif not walking and not step_timer.is_stopped():
        step_timer.stop()

func _on_step_timer_timeout() -> void:
    footstep_player.play()
```

歩き始めた瞬間に1歩目を鳴らし、あとは Timer に任せています。止まったら `stop()` で Timer を止めます。`wait_time` の0.35秒は例の値です。

## 歩行に合わせて鳴らす（アニメーションに合わせる）

歩行アニメーションがある場合は、足が地面に着くフレームで鳴らすと自然です。AnimationPlayer のメソッド呼び出しトラック（Call Method Track）を使うと、アニメーションの正確な時刻に関数を呼べます。

まず、鳴らす関数を用意します。

```gdscript
extends Node2D

@onready var footstep_player: AudioStreamPlayer2D = $FootstepPlayer

func play_footstep() -> void:
    footstep_player.play()
```

1. AnimationPlayer で歩行アニメーションを開き、「Add Track」>「Call Method Track」を選んで、上の関数を書いたスクリプトが付いているノード（プレイヤー）を選びます。
2. 足が着くフレームでタイムラインを右クリックし、「Insert Key」を選びます。
3. ノードのメソッド一覧が出るので、`play_footstep` をダブルクリックしてキーを作ります。
4. 呼ぶメソッドや引数を変えたいときは、キーをクリックしてインスペクターで変更します。

**注意：** 安全のため、エディタでアニメーションをプレビューしているときは、メソッド呼び出しは実行されません。プレビューで音が鳴らないのは正常です。確認はゲームを実行して行ってください。

## 地面の種類ごとに切り替える

草の上と石の上で足音を変えたいときは、地面ごとに AudioStreamRandomizer を作り、鳴らす直前に `stream` を差し替えます。

1. 地面ごとに AudioStreamRandomizer を作り、ファイルとして保存します（例：`steps_grass.tres`、`steps_stone.tres`）。
2. 次のスクリプトの Grass Steps と Stone Steps に、それぞれをインスペクターで設定します。

次のスクリプトの `play_footstep()` は、アニメーション版の `play_footstep()` を置き換えるものです。Timer 版で使う場合は、`footstep_player.play()` の代わりにこの関数を呼んでください。

```gdscript
extends Node2D

@export var grass_steps: AudioStreamRandomizer
@export var stone_steps: AudioStreamRandomizer

var surface: StringName = &"grass"

@onready var footstep_player: AudioStreamPlayer2D = $FootstepPlayer

func play_footstep() -> void:
    var randomizer: AudioStreamRandomizer = grass_steps
    match surface:
        &"stone":
            randomizer = stone_steps
    if randomizer == null:
        return
    if footstep_player.stream != randomizer:
        footstep_player.stream = randomizer
    footstep_player.play()
```

`surface` は、地面を判定する処理から書き換えてください。差し替えは `play()` の直前に行う形にしています。再生中に `stream` を差し替えたときの挙動は、この記事では扱いません。

### コードで AudioStreamRandomizer を作る場合

エディタを使わず、スクリプトで組み立てることもできます。`add_stream()` の第1引数に負の値を渡すと、プールの末尾に追加されます。

```gdscript
func make_footstep_randomizer(sounds: Array[AudioStream]) -> AudioStreamRandomizer:
    var randomizer := AudioStreamRandomizer.new()
    for sound in sounds:
        randomizer.add_stream(-1, sound)
    randomizer.playback_mode = AudioStreamRandomizer.PLAYBACK_RANDOM_NO_REPEATS
    randomizer.random_pitch = 1.05
    randomizer.random_volume_offset_db = 2.0
    return randomizer
```

`add_stream()` の第3引数（重み）は省略すると1.0です。あとから重みを変えるときは `set_stream_probability_weight(index, weight)` を使います。

## 足音が途中で切れるとき（max_polyphony）

AudioStreamPlayer2D の `max_polyphony`（同時に鳴らせる音の最大数）は既定値が1です。上限に達したあとに鳴らすと、最も古い音が切られます。足音の余韻が次の1歩で切れるのが気になる場合は、`max_polyphony` を増やします。筆者のおすすめの出発点は2です。

```gdscript
footstep_player.max_polyphony = 2
```

## よくあるトラブル

**毎回同じ音しか鳴らない。** プールに音が1つしかないと、どのモードでも常に同じ音が鳴ります。`streams_count` と各要素の Stream を確認してください。

**ピッチがまったく変わらない。** `random_pitch` が既定値の1.0のままだと変化しません（`random_pitch_semitones` が0.0の場合も同じです）。

**アニメーションのプレビューで足音が鳴らない。** メソッド呼び出しトラックは、エディタでのプレビュー中は実行されません。ゲームを実行して確認します。

**足音の後ろが切れる。** `max_polyphony` が1のままだと、次の音で前の音が切られます。

[[itch]]
