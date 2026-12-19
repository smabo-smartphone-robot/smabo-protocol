# smabo-protocol

*English / [日本語](./README.md)*

> **smabo** is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together like blocks without tools.
> This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io/en](https://smabo-smartphone-robot.github.io/en/). Other repositories: [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot).

This is the single source of the agreements between the smabo repositories. Edit only this repository; `gen.py` writes each repository's copy.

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

| File | Contents |
|------|----------|
| `protocol.json` | Protocol number, source prefixes, who sends and receives each topic, types, descriptions |
| `face_schema.json` | The shape of the face settings (served by smabo-app, mirrored by smabo-sim) |
| `odometry_cases.json` | Odometry test cases: the tests of smabo-app and smabo-ros (`odom_source:=ros`) check that both compute the same result |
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
| smabo-app | `lib/core/wire/protocol.g.dart`, `test/face_schema.json`, `packages/smabo_hub/lib/src/protocol.g.dart` (the server's routing tables), `packages/smabo_hub/test/odometry_cases.json` |
| smabo-esp32 | `protocol_gen.py` |
| smabo-ros | `smabo_ros_bridge/smabo_ros_bridge/protocol_gen.py`, `smabo_ros/test/odometry_cases.json` |
| smabo-sim | `smabo_sim/protocol_gen.py`, `tests/face_schema.json` |

## Commands with a result, and what programs outside the phone see

- `commands`: commands that answer (`say` on `/speech/say`, `expression` on `/expression`). Send `{"id", args…}` (JSON) on the command topic; the handler answers on the result topic with `{"id", "status", "reason"?}` and the same id. Status follows ROS 2 actions: accepted, succeeded, aborted, rejected. A command without an id is not taken
- The list of outside programs: the server sends `exts` in `/server/info`, the outside programs connected (address, the name and version from their `/hello`, and when they connected). What runs inside an outside program (whether it uses ROS, and so on) is not part of this protocol
- `extension.observe`: copies of the commands web and the app send. Programs outside the phone get them as `/observed/<sender><topic>` (e.g. `/observed/web/cmd_vel`), to look at only
- Registering tools (for the LLM): a program outside the phone sends an array of tool definitions on `/tools` (the same shape as an MCP tool definition, `{"name", "description", "inputSchema", "_meta"?}`) to offer tools to the server's LLM and MCP server. The answer comes on `/tools/status` (with the same `id`, when the list was sent as `{"id", "tools": […]}`). A call arrives on `/tool/call` as `{"id", "name", "args"}`; answer on `/tool/result` with `{"id", "status", "reason"?, "content"?}` and the same id. The tools go away when the program disconnects. A tool whose `_meta` has `smabo/moves` true (or does not say) moves the robot and can be used only when the server's settings allow motion (one at a time). When a call should end, `/tool/cancel` brings `{"id", "reason"}`: stop the motion at once
- A photo from the camera (for the LLM): the server asks smabo-app for one with `/camera/snapshot` (`{"id"}`) and gets it on `/camera/snapshot/result`. It is passed to neither web nor outside programs
- Asking for speech recognition: with "Send to an extension" chosen in the phone's settings as where speech is recognized, `/speech/audio` arrives as `{"id", "data"}` (`data`: a base64 WAV). The program turns it into text and answers on `/speech/recognized` with the same id, `{"id", "data"}`; when it fails, `{"id", "data": "", "error": "why"}`. Only the answer to an id being waited for also goes to the LLM, while it is on (once, within 60 seconds). Speech recognition works with the LLM off too. Without an id, both topics only tell of a recording or a text
- Talking to the LLM in text: a program outside the phone sends `{"id", "text"}` (or the text alone) on `/llm/input` to the server's LLM conversation host. Each answer goes to smabo-web and outside programs on `/llm/reply` (JSON `{"id"?, "input", "via", "text", "ok", "error"?}`). The `id` comes back to the program that asked only. The same `id` sent again is not answered twice: the same reply is sent once more (until 60 seconds after it). To ask again, also after a failure, use a new `id`. It is remembered over a reconnection of the same program, so use strings that do not repeat, such as UUIDs. While the LLM is on, the server itself passes the text of `/speech/recognized` to the conversation host, so do not send it again on `/llm/input`
- smabo-ros's smabo_ros_bridge turns these into ROS 2 actions (`/smabo/say`, `/smabo/set_expression`) and topics, and the settings (REST) into services (`/smabo/esp32/get_config` …)

## The list of joints (so that what drives the joints can change)

Whatever moves joints (the LLM's tools, smabo-web, smabo-ros, the phone's tracking) and the device that drives them (now the ESP32) share only these three. Only the settings screen reads the device's settings (`servos` …).

| Topic | What it carries |
|---|---|
| `/servo/command` | Where to move (joint names, positions, times) |
| `/joint_states` | Where the joints are |
| `/joints` | The list of joints (name, type, range, speed limit, whether it is on, whether its real position can be read); the fields are in [TOPICS.md](TOPICS.md) |

- The server makes the list from the ESP32's `/config`; the ESP32's firmware stays as it is
- Another device sends its own list as `/esp32/joints`, which is joined with the ESP32's into one; a joint named in both belongs to the device that sent its own list
- A device with an arm can also tell the arm's shape (the joints in a row as in a URDF, and the gripper) in the list's `arms`. The server's LLM tools (`move_arm`, `set_gripper`) then move the tip of any arm. Without it the joints can still be moved one by one. The ESP32 does not tell it, so when its arm joints are just `arm_joint_1` to `arm_joint_4`, the server uses the shape of smabo's arm

## The mobile base (so that what drives the robot can change)

In the same way, whatever drives the robot (the LLM's tools, smabo-web, smabo-ros, the phone's tracking) and the device that turns the motors (now the ESP32) share these three.

| Topic | What it carries |
|---|---|
| `/cmd_vel` | How fast to go (forward and turning) |
| `/odom` | Where it is and which way it faces |
| `/base` | The base: whether it drives, whether its movement is measured, speed limits, the wheels' separation and radius; the fields are in [TOPICS.md](TOPICS.md) |

- The server makes `/base` from the ESP32's `/config` and works out `/odom` from its `/wheel_vel` (a left and a right wheel); the ESP32's firmware stays as it is
- Another device sends its own information as `/esp32/base` and the position it works out itself as `/esp32/odom`. They are used instead of the server's, and `/wheel_vel` is not needed
- The settings of a navigation program outside (speed limits, the robot's size) do not follow `/base`; with smabo-ros, for example, set them in `nav2_params.yaml`

## Distance sensors (stopping before obstacles)

The server's LLM tool `move` stops before obstacles from the readings of anything that measures distances, whatever its kind. Three topics are used.

| Topic | Contents |
|---|---|
| `/scan` | One turn of a LiDAR (`sensor_msgs/LaserScan`) |
| `/range` | One distance sensor's reading (`sensor_msgs/Range`). `header.frame_id` is the sensor's name. `max_range` or more means nothing is there; 0 means touched |
| `/sensors` | Where the sensors sit; the fields are in [TOPICS.md](TOPICS.md) |

- The server makes `/sensors` from the ESP32's `/config` (`sensors` and `lidar`). To add a sensor to the ESP32, see [smabo-esp32's README](https://github.com/smabo-smartphone-robot/smabo-esp32/blob/main/README_en.md#adding-a-sensor)
- Another device sends the places on `/esp32/sensors` and the readings on `/esp32/range` (5 or more per second). It may have sensors only; then do not send `/esp32/base` (the device that sends the base's information becomes the one that drives)
- The server looks only at things in the direction of travel and within the robot's width, and stops 10 cm before the robot's edge reaches them. Readings older than 0.6 seconds are not used, and it stops when a sensor falls silent on the way. Without a sensor it drives as before and the result says that nothing looked
- Only `move` looks. Turning on the spot (`turn`), the arm, a person's driving and a navigation program outside are not stopped

## How a program outside can also be a device

A connection on the `/esp32` side has the role "what moves the robot"; it need not be an ESP32. Any program that exchanges the topics of the two sections above can be a device (no ROS needed; smabo-ros is one such program).

1. Check that `devices` in `/server/info` is true (an older server without it cannot do the following)
2. On a connection of the `/esp32` side, send `/esp32/hello`, then tell what can be moved with `/esp32/base` and `/esp32/joints`
3. Take `/cmd_vel` and `/servo/command`, and keep sending `/esp32/odom` and `/esp32/joint_states`
4. To connect as `/ext` too (for navigation or tools), use a second connection and put the same `program` (a unique string) in both hellos: what you send as a device then does not come back to your `/ext` connection

What the server does, the same for every program:

- Several devices may connect (e.g. the ESP32 for the base, another program for the arm). `/cmd_vel` goes only to the device that told of the base, `/servo/command` only to the devices that have those joints. What a device had is gone when it disconnects
- A person comes first. While a browser sends a non-zero `/cmd_vel`, and for 1 second after, a non-zero `/cmd_vel` from a program outside is dropped. A stop (zero) always passes. This holds for the ESP32 as well

What a device must do:

- Stop when `/cmd_vel` breaks off for 0.5 s; stop the base and the joints when the connection to the server is lost
- Keep within its own speed limits and the joints' ranges
- Close the connection when it can no longer move (e.g. its driver died)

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
| 3 | `/speech/say` and `/expression` take JSON with an id and answer on `/speech/say/result` and `/expression/result` (the send-and-forget form is gone). The navigation commands (`/initialpose`, `/nav/command`, `/mode/command`) left the server's tables: smabo-web sends them straight to smabo-ros's rosbridge under their own names. `/goal_pose` is gone Later, still as 3: the navigation commands left this protocol (they are names inside smabo-ros), `exts` in `/server/info` (the list of outside programs), tool registration (`/tools`, `/tools/status`, `/tool/call`, `/tool/result`, `/tool/cancel`), a photo from the camera (`/camera/snapshot`) and talking to the LLM (`/llm/input`, `/llm/reply`) were added. `/speech/audio` and `/speech/recognized` got an `id` (and `error`) field, and their ROS types became `SpeechAudio` and `SpeechText` of `smabo_interfaces` (the JSON only gained fields, so the number stays 3). `/llm/input` and `/llm/reply` got an `id` (the text alone is still taken). Distance sensors (`/range`, `/sensors`) and `size` in `/base` were added |
