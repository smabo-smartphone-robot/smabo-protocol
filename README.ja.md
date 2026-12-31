# smabo-protocol

*[English](./README.md) / 日本語*

> **smabo（スマボ）** は、手のひらサイズのスマホロボット（スマートフォンロボット）です。手持ちのスマホが顔とセンサーになり、工具なしでブロックのように組み立てられます。
> このリポジトリは smabo のプロトコル定義（各リポジトリの写しを生成）です。使い方は [公式サイト](https://smabo-smartphone-robot.github.io/ja/)、ほかのリポジトリは [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot) を見てください。
>
> *smabo is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together without tools. This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io](https://smabo-smartphone-robot.github.io/ja/)*

smabo のリポジトリどうしの決めごとの正本です。ここだけを直し、各リポジトリの写しは `gen.py` で作ります。

正本（オレンジ）から、各リポジトリの写しを作ります。

```mermaid
flowchart LR
  pj["protocol.json<br/>messages.json<br/>face_schema.json<br/>odometry_cases.json"] --> gen["gen.py"]
  gen --> web["smabo-web<br/>protocol.gen.ts"]
  gen --> app["smabo-app<br/>protocol.g.dart<br/>（アプリとサーバー）"]
  gen --> mcu["smabo-mcu<br/>protocol_gen.py"]
  gen --> ros["smabo-ros<br/>protocol_gen.py<br/>smabo_interfaces/msg"]
  gen --> sim["smabo-sim<br/>protocol_gen.py"]
  gen --> md["TOPICS.md"]
  classDef here fill:#fde7c8,stroke:#d9822b,stroke-width:3px,color:#222
  class pj,gen here
```

| ファイル | 中身 |
|----------|------|
| `protocol.json` | プロトコル番号、smabo の各プログラムがどのトピックを送り・受け取るか、サーバーの決まり、型、説明 |
| `messages.json` | smabo 専用のメッセージの型（項目・型・説明）。項目の決まったやり取りは、すべてここか ROS の標準の型を使う |
| `face_schema.json` | 表情の設定の形（smabo-app が配り、smabo-sim が同じものを真似る） |
| `odometry_cases.json` | オドメトリのテストケース。smabo-mcu と smabo-ros（`odom_source:=ros`）の計算が同じ結果になることを、両方のテストで確かめる |
| `TOPICS.md` | トピックの一覧表（生成） |
| `gen.py` | 写しを作る・ずれを確かめる |

## 使い方

smabo の各リポジトリを同じフォルダに並べてチェックアウトします（`smabo-repos/smabo-app`、
`smabo-repos/smabo-protocol` …）。

```bash
python3 gen.py           # 写しを書き出す（チェックアウトしていないリポジトリは飛ばす）
python3 gen.py --check   # ずれていれば一覧を出して終了コード 1
```

書き出す先:

| リポジトリ | ファイル |
|------------|----------|
| smabo-web | `src/ws/protocol.gen.ts` |
| smabo-app | `lib/core/wire/protocol.g.dart`、`test/face_schema.json`、`packages/smabo_server/lib/src/protocol.g.dart`（サーバーのトピックの表） |
| smabo-mcu | `protocol_gen.py`、`tests/odometry_cases.json` |
| smabo-ros | `smabo_ros_bridge/smabo_ros_bridge/protocol_gen.py`、`smabo_interfaces/msg/*.msg`（`messages.json` の型）、`smabo_ros/test/odometry_cases.json` |
| smabo-sim | `smabo_sim/protocol_gen.py`、`tests/face_schema.json` |

## メッセージの型

- 項目の決まったものは、専用の型（`messages.json`）か ROS の標準の型で送る。WebSocket では rosbridge の形なので、`msg` がそのまま型の中身になる（例: `{"op": "publish", "topic": "/speech/say", "msg": {"id": "a1", "text": "こんにちは"}}`）
- 省いた項目は、型の既定値（0・空・false。書いてあればその値）と同じ。速さの上限や大きさの 0 は「わからない」の意味
- `std_msgs/String` のまま JSON や文字を入れるのは、次のものだけ: 項目が機器やファームウェアごとに違う設定（`/config`・`/phone/config`・`/vision/config`・`/vision/config/set`）、往復の確認（`/ping`・`/pong`）
- ツールの `input_schema`（JSON Schema）と `args`（ツールごとに違う引数）は、型の中に JSON の文字列で入れる

## つなぎ方

- どのプログラムも、同じアドレス `ws://<スマホ>:9090` につなぐ。サーバーは、それが smabo のプログラムか、自分で作ったプログラムかを区別しない
- `/hello`（`Hello`）で、名前・版・プロトコル番号と、あれば設定の REST API の番号（`http_port`）を知らせる。名前は自由で、登録は要らない。使うのは、表示・設定の中継先（`http://<スマホ>:9090/devices/<名前>/…`）・プロトコル番号の警告だけ。送らなくてもつながり、IP アドレスで表示される
- 送るトピックを `advertise`、受け取るトピックを `subscribe` する。独自のトピックも使える
- 届く相手: `subscribe` した全員に届く。自分が送ったものは戻らない。`/cmd_vel` などの指令も同じで、誰が送ったものでも読める
- サーバーだけが送るもの（`/server/info`・`/tools/call` など）は、ほかが送ると捨てる。サーバーだけが受け取るもの（`/hello`・`/llm/prompt` など）は、申し込んでも届かない。一覧は [TOPICS.md](TOPICS.md)
- つながっているものの一覧: サーバーは `/server/clients`（`ServerClients`）で、名前・版・アドレス・接続した時刻・送ったトピックと受け取っているトピック・ロボットの機器かどうかを知らせる
- 人が操縦する画面は、つないだあとに `{"op": "control", "action": "join"}` を送る。操縦できるのは、送った画面のうち 1 つだけになる。スマホの設定で「外部に送らない」と選んだトピックも、この画面には届く

## 結果の返る指令と、LLM・音声

- `commands`: 結果の返る指令（発話 `say` は `/speech/say`、表情 `expression` は `/robot_face/expression`）。指令のトピックに id と引数を送ると、受け手（handler）が同じ id で result トピックに `CommandResult`（id・status・reason）を返す。status は ROS 2 のアクションに合わせて accepted・succeeded・aborted・rejected。id のない指令は受け付けない
- ツールの登録（LLM 用）: 外部のプログラムは `/tools/list` に `ToolList`（`Tool` の並び。中身は MCP のツールの定義と同じで、名前・説明・引数の JSON Schema）を送って、サーバーの LLM や MCP サーバーにツールを出せる。結果は `/tools/status`（`ToolList` に付けた `id` が付く）。呼ばれると `/tools/call` に `ToolCall` が届くので、同じ id で `/tools/result` に `ToolResult` を返す。自分のカメラや絵を持つプログラムは、`ToolResult` の `image_mime`・`image_data`（base64、2 MB まで）で画像も返せる。サーバーは、ツールにカメラを見ることを許しているときだけ、画像を LLM と MCP に渡す。切れると、そのツールは消える。`moves` が true のツール（書かなければ true）は体を動かすツールとして扱い、サーバーの設定で体を動かすことを許したときだけ使える（1 度に 1 つ）。やめてほしいときは `/tools/cancel` に `ToolCancel` が届くので、動きをすぐに止める
- カメラの写真（LLM 用）: サーバーは `/camera/snapshot`（id と、カメラの名前 `camera`）で写真を 1 枚求め、`/camera/snapshot/result` で受け取る。`camera` が空か `phone` なら smabo-app が、ほかの名前ならそのカメラを持つプログラムが答える。写真は、ほかには渡さない
- 音声認識の依頼と返事: スマホの設定で音声認識をする場所に「機能拡張に送る」を選ぶと、`/speech/audio` に `id` と `data`（WAV。WebSocket では base64）、`language`（聞き取る言語）が届く。外部のプログラムは文字にして、同じ id で `/speech_to_text` に `id` と `text` を返す。失敗したら `text` を空にして `error` に理由を入れる。LLM（オンのとき）にも渡るのは、待っている id の返事だけ（60 秒以内の 1 回）。音声認識は LLM がオフでも動く。id のない `/speech/audio`・`/speech_to_text` は、録音や文字を知らせるだけ
- LLM の会話（文字）: 外部のプログラムは `/llm/prompt` に `id` と `text`（`text` だけでもよい）を送って、サーバーの LLM の会話ホストに話しかけられる。会話ホストの答えは 1 回ごとに `/llm/response`（`LlmResponse`）で、申し込んだ相手に届く。`id` は頼んだプログラムにだけ返る。同じ `id` をもう一度送っても 2 回は処理せず、同じ返事を送る（返事から 60 秒まで）。もう一度頼むときは新しい `id` にする（失敗の返事も同じ扱い。つなぎ直しても同じプログラムなら覚えているので、`id` は UUID などの重ならない文字列にする）。`/speech_to_text` の文字は、LLM がオンならサーバーが会話ホストに渡すので、`/llm/prompt` に送り直さない
- smabo-ros の smabo_ros_bridge は、これらを ROS 2 のアクション（`/smabo/say`・`/smabo/set_expression`）とトピックにし、設定（REST）をサービス（`/smabo/mcu/get_config` など）にする

## 関節の一覧（関節を動かす機器を替えられるようにする）

関節を動かす側（LLM のツール・smabo-web・smabo-ros・スマホの追従）と、関節を動かす機器（今はマイコン）は、次の 3 つだけでやり取りする。機器の設定（`servos` など）を読むのは、設定画面だけ。

| トピック | 内容 |
|---|---|
| `/joint_trajectory` | 動きの指令（関節の名前・位置・時刻） |
| `/joint_states` | 今の位置 |
| `/joint_info` | 関節の一覧（名前・種類・範囲・速さの上限・有効か・実際の位置を読めるか・位置と速さのどちらで動かすか）。項目は [TOPICS.md](TOPICS.md) |
| `/joint_command` | 速さで動かす関節の指令（`sensor_msgs/JointState` の名前と速さ） |

- 一覧は、関節を動かす機器が、つないだときと変わったときに `/joint_info` で送る（マイコンは `robot_info.py` で設定から作る）
- 機器が複数あるときは、サーバーが 1 つにまとめて配る。同じ名前の関節があれば、先に知らせた機器のものになる
- 回り続ける関節（360° サーボなど）は、種類を `continuous`、`command` を `velocity` にする。範囲はなく、`/joint_command` で動かす。0.5 秒指令がなければ止める。LLM のツールは `spin_joint` で動かす
- アームを持つ機器は、一覧の `arms` でアームの形（URDF の関節の並び・グリッパー）も知らせられる。すると、サーバーの LLM のツール（`move_arm`・`set_gripper`）が、どのアームでも手先を動かせる。なくても、関節ごとには動かせる。マイコンでは、設定の `arms` にある

## 移動ロボットの情報（走らせる機器を替えられるようにする）

走らせる側（LLM のツール・smabo-web・smabo-ros・スマホの追従）と、走らせる機器（今はマイコン）も、同じように次の 3 つでやり取りする。

| トピック | 内容 |
|---|---|
| `/cmd_vel` | 速さの指令（前後の速さと、向きを変える速さ） |
| `/odom` | 今の位置と向き |
| `/mobile_robot_info` | 移動ロボットの情報（走れるか・動いた量を測れるか・速さの上限・横に動けるか・その場で回れるか・車輪の間隔と半径）。項目は [TOPICS.md](TOPICS.md) |

- `/mobile_robot_info` は、走らせる機器が、つないだときと変わったときに送る。複数の機器が送ったときは、走れるもののうち、先に知らせたものを使う
- 車のようにその場で回れない台車は、`min_turning_radius`（曲がれるいちばん小さい円の半径、m）を送る。サーバーの LLM には `turn` を出さず、smabo-web はその場の回転を送らない
- 動いた量を測れる機器（`measured`）は、自分で積分した位置を `/odom` として送る（smabo-mcu はこの形）。サーバーは計算しない。車輪は `/joint_states` に、`/mobile_robot_info` の `wheel_joints` の名前で、角度（rad）と速さ（rad/s）を送る（ROS 2 の joint_state_broadcaster と同じ形）
- 外部のナビゲーションの設定（速さの上限・ロボットの大きさ）は、`/mobile_robot_info` からは変わらない。例えば smabo-ros では、`nav2_params.yaml` で合わせる

## 距離センサー（障害物の手前で止まる）

サーバーの LLM のツール `move` は、距離を測るものなら種類を問わず、その値で障害物の手前で止まる。やり取りは次の 3 つ。

| トピック | 内容 |
|---|---|
| `/scan` | LiDAR の 1 周（`sensor_msgs/LaserScan`） |
| `/range` | 距離センサー 1 つの値（`sensor_msgs/Range`）。`header.frame_id` がセンサーの名前。`null` か `max_range` 以上は「何もない」（ROS 2 では `+Inf`）、0 は「当たっている」 |
| `/sensor_info` | センサーの取り付け位置（前後・左右・高さ・向き・下向きの角度）。項目は [TOPICS.md](TOPICS.md) |

- センサーを持つ機器は、`/sensor_info` で位置を、`/range` で値を送る（1 秒に 5 回以上）。マイコンは、設定の `sensors` と `lidar` から位置を作る。マイコンにセンサーを足す方法は、[smabo-mcu の README](https://github.com/smabo-smartphone-robot/smabo-mcu/blob/main/README.ja.md#センサーを足す)
- センサーだけの機器でもよい。そのときは `/mobile_robot_info` を送らない（移動ロボットの情報を送った機器が、走る機器になるため）
- サーバーは、進む向きの、ロボットの幅の中にある物だけを見る。ロボットの端から 10 cm 手前で止める。0.6 秒より古い値は使わず、走行中にセンサーの値が来なくなったら止める。センサーがなければ、止まらずに走り、結果で「見ていない」と伝える
- 下に向けたセンサー（`pitch` が正）の値は、床までの距離以上なら障害物として扱わない。障害物までの距離は、床に沿った長さに直す
- 見るのは `move` だけ。その場の旋回（`turn`）・アーム・人の操作・外部のナビゲーションは止めない

## カメラ

| トピック | 内容 |
|---|---|
| `/cameras` | カメラの一覧（名前・付いている所・位置・向き・画角・解像度・深さを測れるか）。項目は [TOPICS.md](TOPICS.md) |

- カメラを持つ機器は、つないだときと変わったときに `/cameras` を送る。サーバーがまとめて配る。同じ名前のカメラがあれば、先に知らせた機器のものになる
- スマホのカメラは、smabo-app が `phone` という名前で知らせる
- `parent` にアームの名前を入れると、その手先に付いたカメラになる。サーバーは、関節の角度から今の位置を計算する
- カメラが 2 台以上あるときだけ、LLM のツール `look` にカメラを選ぶ引数が出る

## センサーの値・電池・部品の状態

| トピック | 内容 |
|---|---|
| `/sensor_values` | 任意のセンサーの値（送り元の名前と、値の名前・値・単位の並び） |
| `/battery_state` | 電池（`sensor_msgs/BatteryState`）。どの電池かは `location` で見分ける。スマホの電池は `phone` |
| `/diagnostics` | 部品の状態（`diagnostic_msgs/DiagnosticArray`）。レベル 1 が警告、2 がエラー、0 で直った |

- 値は、送り元と値の名前ごとに、サーバーと smabo-web が最新を持つ。1 つの送り元が、値ごとに別のメッセージで送ってもよい
- サーバーは、`get_status` で LLM に値・電池・警告以上の問題を伝える。切れた送り元の分は消える

## 止める仕組み

| トピック | 内容 |
|---|---|
| `/emergency_stop` | true で止めて止めたまま、false で解除（`std_msgs/Bool`） |

- 止めている間、サーバーは、だれの `/cmd_vel`・`/joint_trajectory`・`/joint_command` も配らない。LLM の動きも中断し、動くツールを断る
- サーバーは今の状態を、あとからつないだ相手にも渡す
- 機器は、true を受けたらモーターと関節を止め、解除まで指令を受けない
- これはソフトウェアの停止で、安全装置ではない。人に危険があるロボットには、電源を切るハードウェアの非常停止を付ける

## ロボットの機器になる方法

サーバーは、`/joint_info`・`/mobile_robot_info`・`/sensor_info` のどれかを送った接続を、ロボットの機器として扱う。マイコンも、自分で作ったプログラムも同じ（ROS は要らない。smabo-ros は、そうしたプログラムの 1 つ）。

1. `ws://<スマホ>:9090` につなぎ、`/server/info` の `protocol` が、自分の番号と同じかを見る
2. `/hello` を送り、動かせるもの・測れるものを `/mobile_robot_info`・`/joint_info`・`/sensor_info` で知らせる
3. `/cmd_vel`・`/joint_trajectory` を受けて動かし、`/odom`・`/joint_states` を送り続ける

機器でないプログラムが送った `/odom`・`/joint_states`・`/scan`・`/range` は、申し込んだ相手に配るだけで、サーバーは計算に使わない。

サーバーがすること（どのプログラムにも同じ）:

- 機器は複数つなげる（例: 台車はマイコン、アームは別のプログラム）。`/cmd_vel` と `/joint_trajectory` は、すべての機器に届くので、自分のものでない関節などの指令は無視する。切れた機器の分は、一覧から消える
- 指令に優先順位はない（`/emergency_stop` で止めている間だけは配らない）。操縦する画面と、ほかのプログラムが同時に送ると、両方が機器に届く。ナビゲーション中は手動の操作をしないなど、使う人が気をつける。操縦する画面どうしは、操縦できるのは 1 つだけ

機器の側が守ること:

- `/cmd_vel` が 0.5 秒とぎれたら止まる。サーバーとの接続が切れたら、台車も関節も止める
- 自分の速さの上限と、関節の範囲に収める
- 動かせなくなったら（ドライバーが落ちたなど）、接続を閉じる

## 変えるとき

1. `protocol.json` と `messages.json` を直す。トピック名を変える・消す、メッセージの型や意味を変えるときは `protocol` を 1 つ上げる
2. `python3 gen.py` で写しを作り、各リポジトリでテストを通してコミットする

## バージョンと互換性

組み合わせられるのは、プロトコル番号（`protocol.json` の `protocol`）が同じものどうしだけ。
サーバー（smabo-app）は、つないできたクライアントの `/hello` のプロトコル番号が違うと、ログに出して知らせます（つなぐことはできます）。
