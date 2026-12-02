# Final Demo: Continuous Marker Path

A two-wheel robot that follows a path of ArUco markers without help. A Raspberry Pi camera finds each marker, measures its distance and angle, and reads the arrow color next to it. An Arduino turns the robot to face the marker, drives up to it, and then turns 90 degrees in the arrow's direction to look for the next one.

**Project board:** [PROJECT_BOARD.md](PROJECT_BOARD.md) (tasks, owners, and status)

## Team

| Label | Subteam | Name |
|-------|---------|------|
| C1 | Controls | Nathan Gebre |
| C2 | Controls | Bryson Lapham |
| V1 | Computer Vision | Jake Toschik |
| V2 | Computer Vision | Megan Brady |

## Demo Requirements

- Find ArUco marker **ID 0** (dictionary `DICT_6X6_50`). The first marker can be about 2 ft away, and each later marker can be up to about 5 ft away.
- Stop **within 18 in** of each marker.
- Turn **90 degrees** at each marker: **green arrow = left**, **red arrow = right**.
- Repeat for every marker on the path, with no keyboard or tether.

## Repository Organization

```
Final_Demo/
├── README.md            <- this file: project overview
├── PROJECT_BOARD.md     <- task board: owners and status
├── Arduino/
│   ├── README.md        <- controls: state machine, controller, serial protocol
│   └── final_demo.ino   <- Arduino motor control code
└── Python/
    ├── README.md        <- vision: detection, distance/angle, arrow color, LCD
    └── final_demo.py    <- Raspberry Pi vision and serial code
```

| Folder | Owner subteam | What it does |
|--------|---------------|--------------|
| [`Arduino/`](Arduino/) | Controls | Reads commands from the Pi, runs the search, align, drive, and arrow-turn moves using encoder feedback |
| [`Python/`](Python/) | Computer Vision | Detects the marker, computes distance and angle, detects the arrow color, sends commands to the Arduino, and updates the LCD |

## How the System Works

```mermaid
flowchart LR
    CAM[Pi Camera] --> PI[Raspberry Pi<br/>final_demo.py]
    PI -- "distance,angle,arrow\n" --> ARD[Arduino<br/>final_demo.ino]
    ARD -- "COMMAND ACCEPTED<br/>MOVEMENT COMPLETE<br/>READY FOR MARKER" --> PI
    PI --> LCD[I2C LCD]
    ARD --> MOT[Motor driver + 2 motors]
    ENC[Wheel encoders] --> ARD
```

1. **Startup:** The Arduino waits 7 s so the Pi camera can start and detect a marker that is already in view.
2. **Search:** If no marker has been seen, the robot turns left in 30 degree steps and pauses 1.5 s after each step so the camera gets a clear frame.
3. **Detect:** The Pi sees marker 0 and an arrow, then sends one line, for example `48.20,-6.35,L`.
4. **Align:** The Arduino turns in place by the marker angle.
5. **Drive:** The Arduino drives forward the measured distance minus 12 in.
6. **Arrow turn:** The Arduino turns 90 degrees left or right.
7. **Rearm:** The Arduino sends `MOVEMENT COMPLETE` and `READY FOR MARKER`. If the next marker is in view, the Pi sends a new command right away. If not, the search starts again after 2 s.

## Quick Start

1. Upload `Arduino/final_demo.ino` to the Arduino (see [Arduino/README.md](Arduino/README.md)).
2. Connect the Arduino to the Pi by USB (shows up as `/dev/ttyACM0`).
3. On the Pi, run `python3 final_demo.py`, or let the autostart script run it on boot (see [Python/README.md](Python/README.md)).
4. Place the robot facing roughly toward the first marker. The robot runs the whole path on its own.
5. On the Pi, press `q` in the camera window to stop the program.

## Serial Message Format (Pi to Arduino)

```
<distance_in>,<angle_deg>,<arrow>\n
```

| Field | Units | Range | Example |
|-------|-------|-------|---------|
| `distance_in` | inches | 24 to 65 (Pi side), 0 to 200 (Arduino side) | `48.20` |
| `angle_deg` | degrees, positive = marker is to the left | -25 to 25 | `-6.35` |
| `arrow` | `L` (green) or `R` (red) | `L` or `R` | `L` |

See the subfolder READMEs for the full list of status and error messages.
