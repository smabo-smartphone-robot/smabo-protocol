# smabo-protocol

*English / [日本語](./README.md)*

> **smabo** is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together like blocks without tools.
> This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io/en](https://smabo-smartphone-robot.github.io/en/). Other repositories: [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot).

This is the single source of the agreements between the smabo repositories. Edit only this repository; `gen.py` writes each repository's copy.

| File | Contents |
|------|----------|
| `protocol.json` | Protocol number, source prefixes, who sends and receives each topic, types, descriptions |
| `face_schema.json` | The shape of the face settings (served by smabo-app, mirrored by smabo-sim) |
| `odometry_cases.json` | Odometry test cases: the tests of smabo-app and smabo-ros (`odom_source:=ros`) check that both compute the same result |
| `TOPICS.md` | Table of topics (generated) |
| `gen.py` | Writes the copies and checks for drift |

The copies in each repository are made from the source (orange).

```mermaid
flowchart LR
  pj["protocol.json<br/>face_schema.json<br/>odometry_cases.json"] --> gen["gen.py"]
  gen --> web["smabo-web<br/>protocol.gen.ts"]
  gen --> app["smabo-app<br/>protocol.g.dart<br/>(app and server)"]
  gen --> esp["smabo-esp32<br/>protocol_gen.py"]
  gen --> ros["smabo-ros<br/>protocol_gen.py"]
  gen --> sim["smabo-sim<br/>protocol_gen.py"]
  gen --> md["TOPICS.md"]
  classDef here fill:#fde7c8,stroke:#d9822b,stroke-width:3px,color:#222
  class pj,gen here
```


## Usage

Check out the smabo repositories side by side in one folder (`smabo-repos/smabo-app`,
`smabo-repos/smabo-protocol`, …).

```bash
python3 gen.py           # write the copies (repositories that are not checked out are skipped)
python3 gen.py --check   # list any drift and exit with code 1
```

Where the copies go:

| Repository | File |
|------------|------|
| smabo-web | `src/ws/protocol.gen.ts` |
| smabo-app | `lib/core/wire/protocol.g.dart`, `test/face_schema.json`, `packages/smabo_hub/lib/src/protocol.g.dart` (the server's routing tables), `packages/smabo_hub/test/odometry_cases.json` |
| smabo-esp32 | `protocol_gen.py` |
| smabo-ros | `smabo_ros_bridge/smabo_ros_bridge/protocol_gen.py`, `smabo_ros/test/odometry_cases.json` |
| smabo-sim | `smabo_sim/protocol_gen.py`, `tests/face_schema.json` |

## Commands with a result, and what programs outside the phone see

- `commands`: commands that answer (`say` on `/speech/say`, `expression` on `/expression`). Send `{"id", args…}` (JSON) on the command topic; the handler answers on the result topic with `{"id", "status", "reason"?}` and the same id. Status follows ROS 2 actions: accepted, succeeded, aborted, rejected. A command without an id is not taken
- The list of outside programs: the server sends `exts` in `/server/info`, the outside programs connected (address, the name and version from their `/hello`, and when they connected). What runs inside an outside program (whether it uses ROS, and so on) is not part of this protocol
- `extension.observe`: copies of the commands web and the app send. Programs outside the phone get them as `/observed/<sender><topic>` (e.g. `/observed/web/cmd_vel`), to look at only
- smabo-ros's smabo_ros_bridge turns these into ROS 2 actions (`/smabo/say`, `/smabo/set_expression`) and topics, and the settings (REST) into services (`/smabo/esp32/get_config` …)

## Making a change

1. Edit `protocol.json`. When you rename or remove a topic, or change a message's type or meaning, raise `protocol` by one.
2. Run `python3 gen.py` to write the copies, make each repository's tests pass, and commit.
3. If you raised the number, add a row to the "Versions and compatibility" table below.

## Versions and compatibility

The server (smabo-app) logs it when a client's `/hello` carries a different protocol number (the client can still connect).

| Protocol | What changed |
|----------|--------------|
| 1 | First version |
| 2 | The server moved from smabo-brain on a PC into smabo-app, and pairing was removed. `/brain/info` renamed `/server/info`. Programs outside the phone (ext) can read `/speech/recognized`, `/vision/detections` and `/vision/markers` |
| 3 | `/speech/say` and `/expression` take JSON with an id and answer on `/speech/say/result` and `/expression/result` (the send-and-forget form is gone). The navigation commands (`/initialpose`, `/nav/command`, `/mode/command`) left the server's tables: smabo-web sends them straight to smabo-ros's rosbridge under their own names. `/goal_pose` is gone Later, still as 3: the navigation commands left this protocol (they are names inside smabo-ros), and `exts` in `/server/info` (the list of outside programs) were added |
