# smabo-protocol

*English / [日本語](./README.md)*

> **smabo** is a palm-sized smartphone robot: your phone becomes its face and sensors, and it snaps together like blocks without tools.
> This repository is the protocol definition that generates each repository's copy. Guides: [smabo-smartphone-robot.github.io/en](https://smabo-smartphone-robot.github.io/en/). Other repositories: [smabo-smartphone-robot](https://github.com/smabo-smartphone-robot).

This is the single source of the agreements between the smabo repositories. Edit only this repository; `gen.py` writes each repository's copy.

The copies in each repository are made from the source (orange).

```mermaid
flowchart LR
  pj["protocol.json<br/>messages.json<br/>face_schema.json<br/>odometry_cases.json"] --> gen["gen.py"]
  gen --> web["smabo-web<br/>protocol.gen.ts"]
  gen --> app["smabo-app<br/>protocol.g.dart<br/>(app and server)"]
  gen --> mcu["smabo-mcu<br/>protocol_gen.py"]
  gen --> ros["smabo-ros<br/>protocol_gen.py<br/>smabo_interfaces/msg"]
  gen --> sim["smabo-sim<br/>protocol_gen.py"]
  gen --> md["TOPICS.md"]
  classDef here fill:#fde7c8,stroke:#d9822b,stroke-width:3px,color:#222
  class pj,gen here
```

| File | Contents |
|------|----------|
| `protocol.json` | Protocol number, the topics each smabo program sends and receives, the server's rules, types, descriptions |
| `messages.json` | smabo's own message types (fields, types, descriptions). Everything with fixed fields uses one of these or a standard ROS type |
| `face_schema.json` | The shape of the face settings (served by smabo-app, mirrored by smabo-sim) |
| `odometry_cases.json` | Odometry test cases: the tests of smabo-mcu and smabo-ros (`odom_source:=ros`) check that both compute the same result |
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
| smabo-app | `lib/core/wire/protocol.g.dart`, `test/face_schema.json`, `packages/smabo_server/lib/src/protocol.g.dart` (the server's routing tables) |
| smabo-mcu | `protocol_gen.py`, `tests/odometry_cases.json` |
| smabo-ros | `smabo_ros_bridge/smabo_ros_bridge/protocol_gen.py`, `smabo_interfaces/msg/*.msg` (the types in `messages.json`), `smabo_ros/test/odometry_cases.json` |
| smabo-sim | `smabo_sim/protocol_gen.py`, `tests/face_schema.json` |

## Message types

- What has fixed fields is sent as a type of its own (`messages.json`) or a standard ROS type. The WebSocket carries rosbridge's form, so `msg` is the message itself (e.g. `{"op": "publish", "topic": "/speech/say", "msg": {"id": "a1", "text": "Hello"}}`)
- A field left out has the type's default (0, empty, false, or the one written there). A speed limit or a size of 0 means "not known"
- Only these stay `std_msgs/String` with JSON or text inside: copies of settings, whose items differ with the device and the firmware (`/config`, `/phone/config`, `/vision/config`, `/vision/config/set`) and the round-trip check (`/ping`, `/pong`)
- A tool's `input_schema` (a JSON Schema) and `args` (different for each tool) are JSON text inside their messages

## Connecting

- Every program connects to the same address, `ws://<phone>:9090`. The server does not tell smabo's own programs from yours
- `/hello` (`Hello`) gives a name, a version, the protocol number and, if there is one, the port of a REST settings API (`http_port`). Any name will do, with nothing to set up. It is used only to be shown, to relay settings (`http://<phone>:9090/devices/<name>/…`) and to warn about a different protocol number. Without it you still connect, shown by your IP address
- `advertise` the topics you send and `subscribe` to those you want. Topics of your own work too
- Who gets a topic: everyone who sent `subscribe` for it, never the sender. Commands such as `/cmd_vel` are no different: whoever sent them, they can be read
- What only the server says (`/server/info`, `/tools/call` …) is dropped when anyone else sends it. What only the server reads (`/hello`, `/llm/prompt` …) is not handed on. See [TOPICS.md](TOPICS.md)
- Who is connected: the server tells it on `/server/clients` (`ServerClients`): name, version, address, when it connected, the topics it sent and reads, and whether it is a device of the robot
- A screen people drive from sends `{"op": "control", "action": "join"}` after connecting. Of the screens that did, one drives at a time. They also get the topics the phone's user chose not to send outside

## Commands with a result, the LLM and speech

- `commands`: commands that answer (`say` on `/speech/say`, `expression` on `/robot_face/expression`). Send an id and the arguments on the command topic; the handler answers on the result topic with a `CommandResult` (id, status, reason) and the same id. Status follows ROS 2 actions: accepted, succeeded, aborted, rejected. A command without an id is not taken
- Registering tools (for the LLM): a program outside the phone sends a `ToolList` on `/tools/list` (`Tool`s: what an MCP tool definition has, a name, a description and a JSON Schema of the arguments) to offer tools to the server's LLM and MCP server. The answer comes on `/tools/status` (with the `id` of the `ToolList`). A call arrives on `/tools/call` as a `ToolCall`; answer on `/tools/result` with a `ToolResult` and the same id. A program with its own camera or pictures can also send a picture in the `ToolResult`'s `image_mime` and `image_data` (base64, up to 2 MB). The server passes it to the LLM and MCP only while tools are allowed to see the camera. The tools go away when the program disconnects. A tool whose `moves` is true (the default) moves the robot and can be used only when the server's settings allow motion (one at a time). When a call should end, `/tools/cancel` brings a `ToolCancel`: stop the motion at once
- A photo from the camera (for the LLM): the server asks for one with `/camera/snapshot` (an id and the camera's name, `camera`) and gets it on `/camera/snapshot/result`. With `camera` empty or `phone` smabo-app answers; with another name, the program that has that camera does. It is passed on to nobody else
- Asking for speech recognition: with "Send to an extension" chosen in the phone's settings as where speech is recognized, `/speech/audio` arrives with an `id`, `data` (a WAV; base64 on the WebSocket) and `language` (what the phone listens for). The program turns it into text and answers on `/speech_to_text` with the same `id` and the `text`; when it fails, with an empty `text` and why in `error`. Only the answer to an id being waited for also goes to the LLM, while it is on (once, within 60 seconds). Speech recognition works with the LLM off too. Without an id, both topics only tell of a recording or a text
- Talking to the LLM in text: a program outside the phone sends an `id` and a `text` (or the `text` alone) on `/llm/prompt` to the server's LLM conversation host. Each answer goes to those who subscribed, on `/llm/response` (`LlmResponse`). The `id` comes back to the program that asked only. The same `id` sent again is not answered twice: the same reply is sent once more (until 60 seconds after it). To ask again, also after a failure, use a new `id`. It is remembered over a reconnection of the same program, so use strings that do not repeat, such as UUIDs. While the LLM is on, the server itself passes the text of `/speech_to_text` to the conversation host, so do not send it again on `/llm/prompt`
- smabo-ros's smabo_ros_bridge turns these into ROS 2 actions (`/smabo/say`, `/smabo/set_expression`) and topics, and the settings (REST) into services (`/smabo/mcu/get_config` …)

## The list of joints (so that what drives the joints can change)

Whatever moves joints (the LLM's tools, smabo-web, smabo-ros, the phone's tracking) and the device that drives them (now smabo-mcu) share only these three. Only the settings screen reads the device's settings (`servos` …).

| Topic | What it carries |
|---|---|
| `/joint_trajectory` | Where to move (joint names, positions, times) |
| `/joint_states` | Where the joints are |
| `/joint_info` | The list of joints (name, type, range, speed limit, whether it is on, whether its real position can be read, whether it is moved by position or by speed); the fields are in [TOPICS.md](TOPICS.md) |
| `/joint_command` | Commands for joints moved by their speed (the names and speeds of a `sensor_msgs/JointState`) |

- The device that drives the joints sends the list as `/joint_info` on connecting and when it changes (smabo-mcu makes it from its settings in `robot_info.py`)
- With several devices the server puts the lists together into one; a joint named in two belongs to the device that told it first
- A joint that keeps turning (a 360° servo, say) has the type `continuous` and the `command` `velocity`. It has no range and is moved with `/joint_command`; it stops when no command has come for 0.5 seconds. The LLM's tool `spin_joint` moves it
- A device with an arm can also tell the arm's shape (the joints in a row as in a URDF, and the gripper) in the list's `arms`. The server's LLM tools (`move_arm`, `set_gripper`) then move the tip of any arm. Without it the joints can still be moved one by one. On smabo-mcu it is in the settings, `arms`

## The mobile robot (so that what drives the robot can change)

In the same way, whatever drives the robot (the LLM's tools, smabo-web, smabo-ros, the phone's tracking) and the device that turns the motors (now smabo-mcu) share these three.

| Topic | What it carries |
|---|---|
| `/cmd_vel` | How fast to go (forward and turning) |
| `/odom` | Where it is and which way it faces |
| `/mobile_robot_info` | The mobile robot: whether it drives, whether its movement is measured, speed limits, whether it moves sideways, whether it turns on the spot, the wheels' separation and radius; the fields are in [TOPICS.md](TOPICS.md) |

- The device that drives sends `/mobile_robot_info` on connecting and when it changes. Of several, the first that can drive counts
- A base that cannot turn on the spot, like a car, sends `min_turning_radius` (the radius of the smallest circle it can turn in, m). The server then offers the LLM no `turn`, and smabo-web sends no turning on the spot
- A device whose movement is measured (`measured`) sends the position it integrated itself as `/odom` (smabo-mcu does). The server computes none. The wheels go on `/joint_states`, named as in `wheel_joints` of `/mobile_robot_info`, with their angle (rad) and speed (rad/s), as ROS 2's joint_state_broadcaster sends them
- The settings of a navigation program outside (speed limits, the robot's size) do not follow `/mobile_robot_info`; with smabo-ros, for example, set them in `nav2_params.yaml`

## Distance sensors (stopping before obstacles)

The server's LLM tool `move` stops before obstacles from the readings of anything that measures distances, whatever its kind. Three topics are used.

| Topic | Contents |
|---|---|
| `/scan` | One turn of a LiDAR (`sensor_msgs/LaserScan`) |
| `/range` | One distance sensor's reading (`sensor_msgs/Range`). `header.frame_id` is the sensor's name. `null`, or `max_range` or more, means nothing is there (`+Inf` in ROS 2); 0 means touched |
| `/sensor_info` | Where the sensors sit (forward, sideways, height, direction, downward angle); the fields are in [TOPICS.md](TOPICS.md) |

- A device with sensors sends their places on `/sensor_info` and the readings on `/range` (5 or more per second). smabo-mcu makes the places from its settings (`sensors` and `lidar`). To add a sensor to smabo-mcu, see [smabo-mcu's README](https://github.com/smabo-smartphone-robot/smabo-mcu/blob/main/README_en.md#adding-a-sensor)
- A device may have sensors only; then do not send `/mobile_robot_info` (the device that sends the mobile robot's information becomes the one that drives)
- The server looks only at things in the direction of travel and within the robot's width, and stops 10 cm before the robot's edge reaches them. Readings older than 0.6 seconds are not used, and it stops when a sensor falls silent on the way. Without a sensor it drives without stopping and the result says that nothing looked
- A sensor tilted down (`pitch` positive) reading the floor's distance or more is not taken as an obstacle. The distance to an obstacle is turned into the length along the floor
- Only `move` looks. Turning on the spot (`turn`), the arm, a person's driving and a navigation program outside are not stopped

## Cameras

| Topic | Contents |
|---|---|
| `/cameras` | The list of cameras (name, what it is fixed to, position, direction, field of view, resolution, whether it measures depth); the fields are in [TOPICS.md](TOPICS.md) |

- A device with cameras sends `/cameras` on connecting and when they change. The server puts the lists together; a camera named twice belongs to the device that told it first
- smabo-app tells of the phone's camera by the name `phone`
- With an arm's name in `parent`, the camera sits on that arm's tip. The server works out where it is now from the joint angles
- Only with two or more cameras does the LLM's tool `look` get an argument to choose one

## Sensor values, batteries and the state of parts

| Topic | Contents |
|---|---|
| `/sensor_values` | Values of any sensor (the sender's name, and a list of value names, values and units) |
| `/battery_state` | A battery (`sensor_msgs/BatteryState`). `location` tells which battery; the phone's is `phone` |
| `/diagnostics` | The state of parts (`diagnostic_msgs/DiagnosticArray`). Level 1 is a warning, 2 an error, 0 fixed |

- The server and smabo-web keep the latest by sender and value name. One sender may send each value in a message of its own
- With `get_status` the server tells the LLM the values, the batteries and the problems from warnings up. A sender that disconnects is dropped

## Stopping

| Topic | Contents |
|---|---|
| `/emergency_stop` | true stops and keeps it stopped, false releases (`std_msgs/Bool`) |

- While stopped the server hands on nobody's `/cmd_vel`, `/joint_trajectory` or `/joint_command`. It also ends the LLM's moves and refuses the moving tools
- The server gives the present state to those that connect later too
- On true a device stops its motors and joints and takes no commands until released
- This is a stop in software, not a safety device. A robot that can hurt people needs a hardware emergency stop that cuts the power

## Being a device of the robot

The server takes a connection that sent any of `/joint_info`, `/mobile_robot_info` and `/sensor_info` for a device of the robot. smabo-mcu and a program of yours are the same in this (no ROS needed; smabo-ros is one such program).

1. Connect to `ws://<phone>:9090` and check that `protocol` in `/server/info` is your own number
2. Send `/hello`, then tell what you can move and measure with `/mobile_robot_info`, `/joint_info` and `/sensor_info`
3. Take `/cmd_vel` and `/joint_trajectory`, and keep sending `/odom` and `/joint_states`

`/odom`, `/joint_states`, `/scan` and `/range` from a program that is not a device are handed to those who read them; the server does not use them for its own work.

What the server does, the same for every program:

- Several devices may connect (e.g. smabo-mcu for the mobile robot, another program for the arm). Every device gets `/cmd_vel` and `/joint_trajectory`, so ignore what is not yours, such as joints you do not have. What a device had is gone when it disconnects
- No command comes before another (except that none is handed on while `/emergency_stop` stops them). When a screen people drive from and another program send at the same time, both reach the device: it is up to you, for example, not to drive by hand during navigation. Among those screens, one drives at a time

What a device must do:

- Stop when `/cmd_vel` breaks off for 0.5 s; stop the wheels and the joints when the connection to the server is lost
- Keep within its own speed limits and the joints' ranges
- Close the connection when it can no longer move (e.g. its driver died)

## Making a change

1. Edit `protocol.json` and `messages.json`. When you rename or remove a topic, or change a message's type or meaning, raise `protocol` by one.
2. Run `python3 gen.py` to write the copies, make each repository's tests pass, and commit.

## Versions and compatibility

Only parts with the same protocol number (`protocol` in `protocol.json`) work together.
The server (smabo-app) logs it when a client's `/hello` carries a different protocol number (the client can still connect).
