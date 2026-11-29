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

Check out the smabo repositories side by side in one folder (`smabo-repos/smabo-brain`,
`smabo-repos/smabo-protocol`, …).

```bash
python3 gen.py           # write the copies (repositories that are not checked out are skipped)
python3 gen.py --check   # list any drift and exit with code 1
```

Where the copies go:

| Repository | File |
|------------|------|
| smabo-brain | `brain/protocol_gen.py` (smabo-brain-ros also uses it through brain.topics) |
| smabo-web | `src/ws/protocol.gen.ts` |
| smabo-app | `lib/core/wire/protocol.g.dart`, `test/face_schema.json` |
| smabo-esp32 | `protocol_gen.py` |
| smabo-sim | `smabo_sim/protocol_gen.py`, `tests/face_schema.json` |

## Making a change

1. Edit `protocol.json`. When you rename or remove a topic, or change a message's type or meaning, raise `protocol` by one.
2. Run `python3 gen.py` to write the copies, make each repository's tests pass, and commit.
3. If you raised the number, add a row to the "Versions and compatibility" table in smabo-brain's README.

smabo-brain's tests (`tests/test_protocol.py`) run `gen.py --check` when this repository is checked out next to it.
