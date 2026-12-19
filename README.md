# smabo-protocol

*[English](./README_en.md) / 日本語*

> **smabo（スマボ）** は、手のひらサイズのスマホロボット（スマートフォンロボット）です。手持ちのスマホが顔とセンサーになり、工具なしでブロックのように組み立てられます。
> このリポジトリは smabo のプロトコル定義（各リポジトリの写しを生成）です。使い方は [公式サイト](https://smabo-smartphone-robot.github.io/)、ほかのリポジトリは [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot) を見てください。
>
> *smabo is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together without tools. This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io](https://smabo-smartphone-robot.github.io/)*

smabo のリポジトリどうしの決めごとの正本です。ここだけを直し、各リポジトリの写しは `gen.py` で作ります。

正本（オレンジ）から、各リポジトリの写しを作ります。

```mermaid
flowchart LR
  pj["protocol.json<br/>face_schema.json<br/>odometry_cases.json"] --> gen["gen.py"]
  gen --> web["smabo-web<br/>protocol.gen.ts"]
  gen --> app["smabo-app<br/>protocol.g.dart<br/>（アプリとサーバー）"]
  gen --> esp["smabo-esp32<br/>protocol_gen.py"]
  gen --> ros["smabo-ros<br/>protocol_gen.py"]
  gen --> sim["smabo-sim<br/>protocol_gen.py"]
  gen --> md["TOPICS.md"]
  classDef here fill:#fde7c8,stroke:#d9822b,stroke-width:3px,color:#222
  class pj,gen here
```

| ファイル | 中身 |
|----------|------|
| `protocol.json` | プロトコル番号、送信元 prefix、誰がどのトピックを送り・受け取るか、型、説明 |
| `face_schema.json` | 表情の設定の形（smabo-app が配り、smabo-sim が同じものを真似る） |
| `odometry_cases.json` | オドメトリのテストケース。smabo-app と smabo-ros（`odom_source:=ros`）の計算が同じ結果になることを、両方のテストで確かめる |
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
| smabo-app | `lib/core/wire/protocol.g.dart`、`test/face_schema.json`、`packages/smabo_hub/lib/src/protocol.g.dart`（ハブの振り分け表）、`packages/smabo_hub/test/odometry_cases.json` |
| smabo-esp32 | `protocol_gen.py` |
| smabo-ros | `smabo_ros_bridge/smabo_ros_bridge/protocol_gen.py`、`smabo_ros/test/odometry_cases.json` |
| smabo-sim | `smabo_sim/protocol_gen.py`、`tests/face_schema.json` |

## 結果の返る指令と、外部のプログラムが見る写し

- `commands`: 結果の返る指令（発話 `say` は `/speech/say`、表情 `expression` は `/expression`）。指令のトピックに `{"id", 引数…}`（JSON）を送ると、受け手（handler）が同じ id で result トピックに `{"id", "status", "reason"?}` を返す。status は ROS 2 のアクションに合わせて accepted・succeeded・aborted・rejected。id のない指令は受け付けない
- 外部のプログラムの一覧: サーバーは `/server/info` の `exts` で、つながっている外部のプログラム（アドレス・`/hello` で名乗った名前と版・接続した時刻）を知らせる。外部のプログラムの中身（ROS を使うかなど）は、この決まりには入らない
- `extension.observe`: web や app が送った指令の写し。外部のプログラムには `/observed/<送り手><トピック>`（例: `/observed/web/cmd_vel`）として届く（見るだけ）
- ツールの登録（LLM 用）: 外部のプログラムは `/tools` にツールの定義の配列（MCP のツールの定義と同じ形 `{"name", "description", "inputSchema", "_meta"?}`）を送って、サーバーの LLM や MCP サーバーにツールを出せる。結果は `/tools/status`（`{"id", "tools": […]}` の形で送ると、同じ `id` が付く）。呼ばれると `/tool/call` に `{"id", "name", "args"}` が届くので、同じ id で `/tool/result` に `{"id", "status", "reason"?, "content"?}` を返す。切れると、そのツールは消える。`_meta` の `smabo/moves` が true のツール（と書いていないツール）は体を動かすツールとして扱い、サーバーの設定で体を動かすことを許したときだけ使える（1 度に 1 つ）。やめてほしいときは `/tool/cancel` に `{"id", "reason"}` が届くので、動きをすぐに止める
- カメラの写真（LLM 用）: サーバーは `/camera/snapshot`（`{"id"}`）で smabo-app に写真を 1 枚求め、`/camera/snapshot/result` で受け取る。写真は web にも外部のプログラムにも渡さない
- 音声認識の依頼と返事: スマホの設定で音声認識をする場所に「機能拡張に送る」を選ぶと、`/speech/audio` に `{"id", "data"}`（`data` は base64 の WAV）が届く。外部のプログラムは文字にして、同じ id で `/speech/recognized` に `{"id", "data"}` を返す。失敗したら `{"id", "data": "", "error": "理由"}` を返す。LLM（オンのとき）にも渡るのは、待っている id の返事だけ（60 秒以内の 1 回）。音声認識は LLM がオフでも動く。id のない `/speech/audio`・`/speech/recognized` は、録音や文字を知らせるだけ
- LLM の会話（文字）: 外部のプログラムは `/llm/input` に `{"id", "text"}`（文だけでもよい）を送って、サーバーの LLM の会話ホストに話しかけられる。会話ホストの答えは 1 回ごとに `/llm/reply`（JSON `{"id"?, "input", "via", "text", "ok", "error"?}`）で、smabo-web と外部のプログラムに届く。`id` は頼んだプログラムにだけ返る。同じ `id` をもう一度送っても 2 回は処理せず、同じ返事を送る（返事から 60 秒まで）。もう一度頼むときは新しい `id` にする（失敗の返事も同じ扱い。つなぎ直しても同じプログラムなら覚えているので、`id` は UUID などの重ならない文字列にする）。`/speech/recognized` の文字は、LLM がオンならサーバーが会話ホストに渡すので、`/llm/input` に送り直さない
- smabo-ros の smabo_ros_bridge は、これらを ROS 2 のアクション（`/smabo/say`・`/smabo/set_expression`）とトピックにし、設定（REST）をサービス（`/smabo/esp32/get_config` など）にする

## 関節の一覧（関節を動かす機器を替えられるようにする）

関節を動かす側（LLM のツール・smabo-web・smabo-ros・スマホの追従）と、関節を動かす機器（今は ESP32）は、次の 3 つだけでやり取りする。機器の設定（`servos` など）を読むのは、設定画面だけ。

| トピック | 内容 |
|---|---|
| `/servo/command` | 動きの指令（関節の名前・位置・時刻） |
| `/joint_states` | 今の位置 |
| `/joints` | 関節の一覧（名前・種類・範囲・速さの上限・有効か・実際の位置を読めるか）。項目は [TOPICS.md](TOPICS.md) |

- 一覧は、サーバーが ESP32 の `/config` から作る。ESP32 のファームウェアは、そのままでよい
- 別の機器は、自分の一覧を `/esp32/joints` として送る。ESP32 の一覧とは合わせて 1 つになり、同じ名前の関節は、自分で一覧を送った機器のものになる
- アームを持つ機器は、一覧の `arms` でアームの形（URDF の関節の並び・グリッパー）も知らせられる。すると、サーバーの LLM のツール（`move_arm`・`set_gripper`）が、どのアームでも手先を動かせる。なくても、関節ごとには動かせる。ESP32 は形を送らないので、関節が `arm_joint_1`〜`arm_joint_4` だけのときは、サーバーが smabo のアームの形を使う

## 台車の情報（走らせる機器を替えられるようにする）

走らせる側（LLM のツール・smabo-web・smabo-ros・スマホの追従）と、走らせる機器（今は ESP32）も、同じように次の 3 つでやり取りする。

| トピック | 内容 |
|---|---|
| `/cmd_vel` | 速さの指令（前後の速さと、向きを変える速さ） |
| `/odom` | 今の位置と向き |
| `/base` | 台車の情報（走れるか・動いた量を測れるか・速さの上限・車輪の間隔と半径）。項目は [TOPICS.md](TOPICS.md) |

- `/base` は、サーバーが ESP32 の `/config` から作る。`/odom` は、サーバーが ESP32 の `/wheel_vel`（左右 2 輪の速さ）から計算する。ESP32 のファームウェアは、そのままでよい
- 別の機器は、自分の情報を `/esp32/base`、自分で計算した位置を `/esp32/odom` として送る。そのときは、サーバーが作ったものの代わりに使われ、`/wheel_vel` は要らない
- 外部のナビゲーションの設定（速さの上限・ロボットの大きさ）は、`/base` からは変わらない。例えば smabo-ros では、`nav2_params.yaml` で合わせる

## 距離センサー（障害物の手前で止まる）

サーバーの LLM のツール `move` は、距離を測るものなら種類を問わず、その値で障害物の手前で止まる。やり取りは次の 3 つ。

| トピック | 内容 |
|---|---|
| `/scan` | LiDAR の 1 周（`sensor_msgs/LaserScan`） |
| `/range` | 距離センサー 1 つの値（`sensor_msgs/Range`）。`header.frame_id` がセンサーの名前。`max_range` 以上は「何もない」、0 は「当たっている」 |
| `/sensors` | センサーの取り付け位置。項目は [TOPICS.md](TOPICS.md) |

- `/sensors` は、サーバーが ESP32 の `/config`（`sensors` と `lidar`）から作る。ESP32 にセンサーを足す方法は、[smabo-esp32 の README](https://github.com/smabo-smartphone-robot/smabo-esp32#センサーを足す)
- 別の機器は、`/esp32/sensors` で位置を、`/esp32/range` で値を送る（1 秒に 5 回以上）。センサーだけの機器でもよい。そのときは `/esp32/base` を送らない（台車の情報を送った機器が、走る機器になるため）
- サーバーは、進む向きの、ロボットの幅の中にある物だけを見る。ロボットの端から 10 cm 手前で止める。0.6 秒より古い値は使わず、走行中にセンサーの値が来なくなったら止める。センサーがなければ、今までどおり走り、結果で「見ていない」と伝える
- 見るのは `move` だけ。その場の旋回（`turn`）・アーム・人の操作・外部のナビゲーションは止めない

## 外部のプログラムが機器にもなる方法

`/esp32` の接続は「ロボットを動かす機器」の役割で、ESP32 でなくてもよい。どのプログラムも、上の 2 つの節のトピックをやり取りすれば機器になれる（ROS は要らない。smabo-ros は、そうしたプログラムの 1 つ）。

1. `/server/info` の `devices` が true かを見る（ない古いサーバーでは、以下は使えない）
2. `/esp32` の側の接続で `/esp32/hello` を送り、動かせるものを `/esp32/base`・`/esp32/joints` で知らせる
3. `/cmd_vel`・`/servo/command` を受けて動かし、`/esp32/odom`・`/esp32/joint_states` を送り続ける
4. ナビゲーションやツールのために `/ext` でもつなぐときは、別の接続にして、両方の hello に同じ `program`（重ならない文字列）を付ける。自分が機器として送ったデータは、自分の `/ext` には戻らない

サーバーがすること（どのプログラムにも同じ）:

- 機器は複数つなげる（例: 台車は ESP32、アームは別のプログラム）。`/cmd_vel` は台車の情報を送った機器だけに、`/servo/command` はその関節を持つ機器だけに届く。切れた機器の分は、一覧から消える
- 人の操作を優先する。ブラウザーから 0 以外の `/cmd_vel` が来ている間とその後の 1 秒は、外部のプログラムの 0 以外の `/cmd_vel` を捨てる。停止（0）はいつでも通す。ESP32 を動かすときも同じ

機器の側が守ること:

- `/cmd_vel` が 0.5 秒とぎれたら止まる。サーバーとの接続が切れたら、台車も関節も止める
- 自分の速さの上限と、関節の範囲に収める
- 動かせなくなったら（ドライバーが落ちたなど）、接続を閉じる

## 変えるとき

1. `protocol.json` を直す。トピック名を変える・消す、メッセージの型や意味を変えるときは `protocol` を 1 つ上げる
2. `python3 gen.py` で写しを作り、各リポジトリでテストを通してコミットする
3. 番号を上げたら、下の「バージョンと互換性」の表に行を足す

## バージョンと互換性

サーバー（smabo-app）は、つないできたクライアントの `/hello` のプロトコル番号が違うと、ログに出して知らせます（つなぐことはできます）。

| プロトコル | 変わったこと |
|------------|--------------|
| 1 | 最初の版 |
| 2 | サーバーが PC の smabo-brain から smabo-app に移り、ペアリングをなくした。`/brain/info` を `/server/info` に改名。外部のプログラム（ext）が `/speech/recognized`・`/vision/detections`・`/vision/markers` を受け取れるようにした |
| 3 | `/speech/say`・`/expression` を、id 付きの JSON を送ると結果（`/speech/say/result`・`/expression/result`）が返る形に変えた（送りっぱなしの形をなくした）。ナビの指令（`/initialpose`・`/nav/command`・`/mode/command`）をサーバーの表から外し、smabo-web が smabo-ros の rosbridge に正式な名前で直接送る形にした。`/goal_pose` をなくした。のちに（同じ 3 のまま）、ナビの指令は smabo-ros の中の名前としてこの決まりから外し、`/server/info` の `exts`（外部のプログラムの一覧）と、ツールの登録（`/tools`・`/tools/status`・`/tool/call`・`/tool/result`・`/tool/cancel`）と、カメラの写真（`/camera/snapshot`）と、LLM の会話（`/llm/input`・`/llm/reply`）を足した。`/speech/audio`・`/speech/recognized` に `id`（と `error`）の欄を足し、ROS の型を `smabo_interfaces` の `SpeechAudio`・`SpeechText` に変えた（JSON では欄が増えただけなので、番号は 3 のまま）。`/llm/input`・`/llm/reply` に `id` を足した（文だけの形も受け付ける）。距離センサー（`/range`・`/sensors`）と、`/base` の `size` を足した |
