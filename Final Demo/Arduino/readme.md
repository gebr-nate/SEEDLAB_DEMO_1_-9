
# Arduino: Motor Control and State Machine

`final_demo.ino` runs on the Arduino. It gets marker commands from the Raspberry Pi over USB serial and moves the robot with closed-loop control from the wheel encoders. Each marker goes through the same cycle: **search, align, drive, arrow turn**. Then the Arduino rearms for the next marker.

Back to the [project overview](../README.md) · [Project board](../PROJECT_BOARD.md)

## Files

| File | Description |
|------|-------------|
| `final_demo.ino` | State machine, serial parser, encoder interrupts, and the position/velocity controllers |

## Hardware and Pins

| Signal | Left wheel (index 0) | Right wheel (index 1) |
|--------|----------------------|-----------------------|
| Motor direction | pin 7 | pin 8 |
| Motor PWM | pin 9 | pin 10 |
| Encoder A (interrupt, rising edge) | pin 2 | pin 3 |
| Encoder B (direction) | pin 5 | pin 6 |
| Motor driver enable | pin 4 (shared) | pin 4 (shared) |

| Robot geometry | Value |
|----------------|-------|
| Wheel diameter | 5.9 in (radius 2.95 in) |
| Track width (wheel to wheel) | 15.0 in |
| Encoder counts per wheel revolution | 800 |
| Battery voltage used for PWM scaling | 7.6 V |

## State Machine

```mermaid
stateDiagram-v2
    [*] --> INITIAL_WAIT
    INITIAL_WAIT --> ALIGN_TURN: command received
    INITIAL_WAIT --> SEARCH_TURN: 7 s with no command
    SEARCH_TURN --> SEARCH_WAIT: 30° step finished
    SEARCH_WAIT --> SEARCH_TURN: pause over (1.5 s, or 2 s after an arrow turn)
    SEARCH_TURN --> ALIGN_TURN: command received
    SEARCH_WAIT --> ALIGN_TURN: command received
    ALIGN_TURN --> DRIVE: facing marker
    DRIVE --> ARROW_TURN: 12 in from marker
    ARROW_TURN --> SEARCH_WAIT: 90° turn done<br/>prints MOVEMENT COMPLETE, READY FOR MARKER
```

| Mode | What the robot does |
|------|---------------------|
| `INITIAL_WAIT` | Motors off. Waits up to 7 s for the Pi to see the first marker. |
| `SEARCH_TURN` | Turns left 30 degrees in place. |
| `SEARCH_WAIT` | Motors off. Pauses so the camera gets a steady frame (1.5 s normally, 2 s right after an arrow turn). |
| `ALIGN_TURN` | Turns in place by the angle the Pi sent. |
| `DRIVE` | Drives straight for (distance − 12 in). |
| `ARROW_TURN` | Turns 90 degrees left (`L`) or right (`R`). |
| `DONE` | Defined but not used. The robot always goes back to `SEARCH_WAIT` so it can keep following the path. |

Commands are only accepted in `INITIAL_WAIT`, `SEARCH_TURN`, and `SEARCH_WAIT`. A command that arrives during a search turn stops that turn and starts the align turn right away.

## Movement Math

Every move is set as a target wheel angle (radians), measured from the encoder counts when the move started.

**Turning in place** by a robot angle φ (in radians). Each wheel travels along an arc with a radius of half the track width:

$$
\theta_{wheel} = \frac{\dfrac{T}{2}\,\phi}{r} = \frac{7.5\,\phi}{2.95}
$$

The two wheels get opposite signs. A positive angle (marker to the left) turns the robot left. For example, a 90 degree arrow turn works out to about 3.99 rad per wheel.

**Driving straight** to 12 in short of the marker, where d is the distance in inches:

$$
\theta_{wheel} = \frac{d - 12}{r}
$$

Both wheels get the same target. In this robot's wiring, forward is the negative direction. If d is less than 12 in, the drive distance is set to 0.

## Controller

The loop runs every **10 ms** and has two layers for each wheel:

1. **Position PI (outer loop)** turns position error into a desired wheel speed.
   - `Kp_pos = 5.0`, `Ki_pos = 0.5`
   - Desired speed is limited to ±6.5 rad/s (`MAX_SPEED`).
   - Anti-windup: the integrator does not build up while the speed is saturated.
   - Inside a ±0.05 rad deadband, desired speed is 0 and the integrator resets.
2. **Velocity P (inner loop)** turns speed error into motor voltage.
   - `Kp = 2.5`
   - Voltage is changed to PWM as follows, capped at 255:

$$
\text{PWM} = \frac{255\,\lvert V \rvert}{7.6}
$$

A move **finishes** when both wheels stay inside the 0.05 rad deadband for 10 samples in a row (100 ms), or after a 24 s timeout so the robot can never get stuck in one move.

## Serial Protocol

Baud rate: **115200**. Every message ends with `\n`.

### Pi to Arduino

```
<distance_in>,<angle_deg>,<L|R>
```

Example: `48.20,-6.35,L`. This means the marker is 48.2 in away and 6.35 degrees to the right, and the robot should turn left after reaching it.

Checks before a command is accepted:

| Check | Limit | Error printed if it fails |
|-------|-------|---------------------------|
| Distance is a number followed by `,` | n/a | `ERROR: DISTANCE FORMAT` |
| Angle is a number | n/a | `ERROR: ANGLE FORMAT` |
| Arrow is `,L` or `,R` (required when `ENABLE_ARROW_TURN = true`) | n/a | `ERROR: ARROW FORMAT` |
| Angle range | −25° to 25° | `ERROR: ANGLE RANGE` |
| Distance range | above 0 in, up to 200 in | `ERROR: DISTANCE RANGE` |
| Robot is not already moving to a marker | n/a | `ERROR: NOT SEARCHING` |

### Arduino to Pi

| Message | When it is sent |
|---------|-----------------|
| `ARDUINO READY` | At startup (also after a reset caused by opening the serial port) |
| `WAITING FOR MARKER` / `READY FOR MARKER` | At startup, during the 7 s detection window |
| `RECEIVED: <line>` | Echo of every line received (for debugging) |
| `COMMAND ACCEPTED` | Command passed all checks; alignment starts |
| `NO MARKER - STARTING SEARCH` | 7 s passed with no command |
| `MOVEMENT COMPLETE` | Arrow turn finished |
| `READY FOR MARKER` | Right after `MOVEMENT COMPLETE`; the Pi may send the next marker |

## Configuration

| Constant | Value | Purpose |
|----------|-------|---------|
| `ENABLE_ARROW_TURN` | `true` | Requires the arrow field and does the 90 degree turn. If `false`, the robot accepts `distance,angle` only and skips the arrow turn. |
| `INITIAL_WAIT_MS` | 7000 | Startup detection window |
| `SEARCH_STEP_DEG` | 30.0 | Size of each search turn |
| `SEARCH_PAUSE_MS` | 1500 | Pause after each search step |
| `AFTER_ARROW_WAIT_MS` | 2000 | Pause after an arrow turn before searching |
| `STOP_DISTANCE_IN` | 12.0 | How far short of the marker to stop |
| `MAX_ANGLE_DEG` | 25.0 | Largest accepted align angle |
| `TURN_SIGN` | −1.0 | Flips the turn direction to match motor wiring |
| `POS_DEADBAND_RAD` | 0.05 | "Close enough" band for each wheel |
| `SETTLE_SAMPLES` | 10 | Samples inside the band before a move counts as done |
| `MOVE_TIMEOUT_MS` | 24000 | Longest time allowed for one move |

## Uploading

1. Open `final_demo.ino` in the Arduino IDE. The IDE asks to put it in a folder with the same name; click OK.
2. Select the board and port, then upload.
3. Open the Serial Monitor at **115200 baud** with **Newline** line ending to test by hand. For example, send `40,10,L`.
4. Close the Serial Monitor before starting the Pi program, since only one program can use the port at a time.

## Troubleshooting

| Symptom | Likely cause / fix |
|---------|--------------------|
| Robot turns the wrong way | Flip `TURN_SIGN`, or check the encoder B signs in `encoderISR1` / `encoderISR2` |
| Robot drives backward | Check the direction pin logic in the motor loop (the right motor is inverted) |
| Turns are short or long | Measure and update `TRACK_WIDTH_IN` and `WHEEL_DIAMETER_IN` |
| Robot oscillates at the end of a move | Lower `Kp_pos` or `Ki_pos`, or widen `POS_DEADBAND_RAD` slightly |
| Pi keeps getting `ERROR: ARROW FORMAT` | The Pi is sending without the `,L` / `,R` field while `ENABLE_ARROW_TURN = true` |
