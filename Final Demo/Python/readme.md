
# Python: Raspberry Pi Vision and Serial Interface

`final_demo.py` runs on the Raspberry Pi. It finds ArUco marker **ID 0**, estimates its distance and angle, reads the arrow color next to it, and sends one command to the Arduino. It then waits for the Arduino to finish moving before it sends the next one. It also shows status on a 16x2 I2C LCD and a live camera window.

Back to the [project overview](../README.md) · [Project board](../PROJECT_BOARD.md)

## Files

| File | Description |
|------|-------------|
| `final_demo.py` | Camera loop, marker detection, distance/angle math, arrow detection, Arduino handshake, LCD thread |

## Requirements

**Hardware:** Raspberry Pi, USB camera (index 0), Adafruit RGB 16x2 character LCD on I2C, Arduino on USB at `/dev/ttyACM0`.

**Python packages:**

```bash
pip install opencv-contrib-python pyserial adafruit-blinka adafruit-circuitpython-charlcd
```

OpenCV must include the `aruco` module (`opencv-contrib-python`). The code uses `aruco.DetectorParameters()`, which needs OpenCV 4.7 or newer.

## Running

```bash
python3 final_demo.py
```

- The program waits 2 s after opening the serial port, because opening the port resets the Arduino.
- A window called **"aruco detection"** shows the camera feed with the detected marker, its center dot, and a green center line.
- Press **`q`** in the camera window to quit. The camera and serial port close cleanly.
- `cv2.imshow` needs a display. If the autostart script runs before the desktop is up, start it after login or remove the display lines.

## Processing Pipeline (each frame)

1. **Read Arduino messages** without blocking, and update the handshake flags.
2. **Capture** a 640x480 frame and convert it to grayscale.
3. **Detect** ArUco markers (`DICT_6X6_50`, `minMarkerPerimeterRate = 0.01` so small, far markers are still found).
4. If **marker 0** is found:
   - compute **distance** and **angle**
   - detect the **arrow color**
   - if the Arduino is ready, the distance is in range, and an arrow was seen, **send the command**
5. **Update the LCD** and the camera window.

## Distance and Angle

**Distance** uses the width of the marker's top edge in pixels. A marker that looks half as wide is twice as far away:

$$
d_{in} = \frac{1251.5}{w_{px}}
$$

The constant 1251.5 was found by calibration (known distance × measured pixel width).

**Angle** uses the horizontal offset of the marker center from the image center (x = 320) and the calibrated focal length, f<sub>x</sub> = 652.5 px:

$$
\theta = \arctan\!\left(\frac{320 - x_{center}}{652.5}\right)
$$

A positive angle means the marker is **left** of center, and the Arduino turns left. A negative angle means right.

## Arrow Detection

`detect_arrow()` looks for colored pixels in a region around the marker:

- **Search region:** 2 marker widths to the left and right of the marker, and half a marker height above and below it.
- **Color masks (HSV):**

| Color | Meaning | Hue | Saturation | Value |
|-------|---------|-----|------------|-------|
| Green | `L` (turn left) | 35 to 85 | 80 to 255 | 60 to 255 |
| Red | `R` (turn right) | 0 to 10 and 170 to 179 | 100 to 255 | 70 to 255 |

- **Decision:** a color wins if it has more than the minimum pixel count **and** at least twice as many pixels as the other color. The minimum is the larger of 20 pixels and 3% of the marker's box area. If neither color wins, it returns `None` and nothing is sent.

## Arduino Handshake

The Pi sends **one command per marker** and waits for the Arduino to say it is ready again.

| Arduino says | Pi does |
|--------------|---------|
| `ARDUINO READY` | Resets and allows a command (startup or Arduino reset) |
| `COMMAND ACCEPTED` | Marks the command as sent; stops sending |
| `MOVEMENT COMPLETE` | Adds 1 to `markers_completed`; waits for rearm |
| `READY FOR MARKER` | Allows the next command |

Command format: `"{distance:.2f},{angle:.2f},{L|R}\n"`, for example `48.20,-6.35,L`.

A command is only sent when **all** of these are true:

- `arduino_ready` is true and no command is pending
- an arrow (`L` or `R`) was detected
- the distance is between **24 in** and **65 in** (this filters out bad readings and markers that are too far away)
- the reading is stable for `STABLE_FRAMES` frames (set to 1, so it sends on the first good frame)

## LCD Display

The LCD updates on its own thread through a 1-slot queue so it never slows down the camera loop. It only updates when the message changes.

| Situation | LCD text |
|-----------|----------|
| Marker visible | `Marker Detected` / `X Angle: <deg>` |
| No marker, Arduino ready | `Searching...` |
| No marker, Arduino moving | `Arduino busy` |

## Configuration

| Variable | Value | Purpose |
|----------|-------|---------|
| `ENABLE_ARROW_TURN` | `True` | Sends `distance,angle,arrow`. If `False`, sends `distance,angle` (must match the Arduino setting). |
| `MIN_MARKER_DISTANCE_IN` | 24.0 | Closest marker distance that will be sent |
| `MAX_MARKER_DISTANCE_IN` | 65.0 | Farthest marker distance that will be sent (5 ft plus margin) |
| `STABLE_FRAMES` | 1 | Number of matching frames needed before sending |
| `distance_constant` | 1251.5 | Distance calibration constant |
| `fx` | 652.5 | Camera focal length in pixels |
| Serial port | `/dev/ttyACM0`, 115200 baud | Arduino connection |

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| Marker found but nothing is sent | No arrow detected (check the lighting and HSV ranges), or the distance is outside 24 to 65 in |
| Distance is wrong | Recalibrate `distance_constant` at a known distance |
| Angle sign is backwards | Check that the camera is not mirrored; positive should mean marker to the left |
| `Arduino busy` never clears | The Arduino did not send `READY FOR MARKER`; check the Arduino serial output |
| `could not open port /dev/ttyACM0` | Close the Arduino Serial Monitor, or check the port with `ls /dev/ttyACM*` |
