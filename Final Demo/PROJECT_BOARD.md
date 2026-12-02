
# Project Board: Final Demo

## Team

| Label | Subteam | Name |
|-------|---------|------|
| C1 | Controls | Nathan Gebre |
| C2 | Controls | Bryson Lapham |
| V1 | Computer Vision | Jake Toschik |
| V2 | Computer Vision | Megan Brady |

Deadline: **[fill in final demo date]**

Goal: Follow a continuous path of ArUco markers (ID 0). At each marker the robot stops within 18 in, turns 90 degrees in the direction of the arrow (green = left, red = right), and then finds the next marker.

## Controls

| Task | Owner | Status |
|------|-------|--------|
| Rework the state machine so it runs continuously (search, align, drive, arrow turn, repeat) | C1 | Done |
| 7 second startup window so the Pi can detect a marker that is already in view | C1 | Done |
| Step search: 30 degree turns with a 1.5 s pause between each one | C1 | Done |
| Align turn to the marker angle (limited to ±25 degrees) | C2 | Done |
| Drive to the marker and stop 12 in short of it (requirement: within 18 in) | C2 | Done |
| 90 degree arrow turn (left and right) | C1 | Done |
| Rearm after each marker (send MOVEMENT COMPLETE and READY FOR MARKER, 2 s settle wait) | C1 | Done |
| Serial parser with range checks and debug/error messages | C2 | Done |
| Tune position PI and velocity loop gains, settle check, and move timeout | C2 | Done |
| Untethered full-path testing | C1 | Done |

## Computer Vision

| Task | Owner | Status |
|------|-------|--------|
| Calibrate the distance constant and focal length (fx) | V1 | Done |
| Detect marker 0 from 2 ft to 5 ft away | V2 | Done |
| Distance and angle from marker pixel width and center offset | V1 | Done |
| Arrow color detection in a search region around the marker | V2 | Done |
| Distance range filter (24 to 65 in) so far or false markers are ignored | V1 | Done |
| Handshake with Arduino (READY FOR MARKER / COMMAND ACCEPTED / MOVEMENT COMPLETE) | V1 | Done |
| Threaded LCD status display | V2 | Done |
| Autostart script on Pi boot (no keyboard) | V2 | Done |
| Detection testing under different lighting and starting rotations | V1, V2 | Done |

## Shared

| Task | Owner | Status |
|------|-------|--------|
| Pi to Arduino interface (message format and handshake) | C2, V1 | Done |
| Full continuous-path system tests | C1, C2, V1, V2 | Done |
| Final Demo folder, READMEs, and commented code on GitHub | C2, V2 | Done |
| Team agenda and minutes (upload to Canvas) | C1, C2, V1, V2 | Done |
| Reflection logs (individual, on Canvas) | C1, C2, V1, V2 | Done |
