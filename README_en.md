# smabo-protocol

*English / [日本語](./README.md)*

> **smabo** is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together like blocks without tools.
> This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io/en](https://smabo-smartphone-robot.github.io/en/). Other repositories: [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot).

This is the single source of the agreements between the smabo repositories. Edit only this repository; `gen.py` writes each repository's copy.

| File | Contents |
|------|----------|
| `protocol.json` | Protocol number, source prefixes, who sends and receives each topic, types, descriptions |
| `face_schema.json` | The shape of the face settings (served by smabo-app, mirrored by smabo-sim) |
| `TOPICS.md` | Table of topics (generated) |
| `gen.py` | Writes the copies and checks for drift |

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
| smabo-app | `lib/core/wire/protocol.g.dart`, `test/face_schema.json`, `packages/smabo_hub/lib/src/protocol.g.dart` (the server's routing tables) |
| smabo-esp32 | `protocol_gen.py` |
| smabo-ros | `smabo_ros_bridge/smabo_ros_bridge/protocol_gen.py` |
| smabo-sim | `smabo_sim/protocol_gen.py`, `tests/face_schema.json` |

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
