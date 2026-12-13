# smabo-protocol

*[English](./README_en.md) / 日本語*

> **smabo（スマボ）** は、手のひらサイズのスマホロボット（スマートフォンロボット）です。手持ちのスマホが顔とセンサーになり、工具なしでブロックのように組み立てられます。
> このリポジトリは smabo のプロトコル定義（各リポジトリの写しを生成）です。使い方は [公式サイト](https://smabo-smartphone-robot.github.io/)、ほかのリポジトリは [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot) を見てください。
>
> *smabo is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together without tools. This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io](https://smabo-smartphone-robot.github.io/)*

smabo のリポジトリどうしの決めごとの正本です。ここだけを直し、各リポジトリの写しは `gen.py` で作ります。

| ファイル | 中身 |
|----------|------|
| `protocol.json` | プロトコル番号、送信元 prefix、誰がどのトピックを送り・受け取るか、型、説明 |
| `face_schema.json` | 表情の設定の形（smabo-app が配り、smabo-sim が同じものを真似る） |
| `odometry_cases.json` | オドメトリのテストケース。smabo-app と smabo-ros（`odom_source:=ros`）の計算が同じ結果になることを、両方のテストで確かめる |
| `TOPICS.md` | トピックの一覧表（生成） |
| `gen.py` | 写しを作る・ずれを確かめる |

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
- smabo-ros の smabo_ros_bridge は、これらを ROS 2 のアクション（`/smabo/say`・`/smabo/set_expression`）とトピックにし、設定（REST）をサービス（`/smabo/esp32/get_config` など）にする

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
| 3 | `/speech/say`・`/expression` を、id 付きの JSON を送ると結果（`/speech/say/result`・`/expression/result`）が返る形に変えた（送りっぱなしの形をなくした）。ナビの指令（`/initialpose`・`/nav/command`・`/mode/command`）をサーバーの表から外し、smabo-web が smabo-ros の rosbridge に正式な名前で直接送る形にした。`/goal_pose` をなくした。のちに（同じ 3 のまま）、ナビの指令は smabo-ros の中の名前としてこの決まりから外し、`/server/info` の `exts`（外部のプログラムの一覧）を足した |
