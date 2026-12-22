# Smart Logistics System

**ECTE471 · Team robotics project** &nbsp; / &nbsp; [Original repository](https://github.com/Abyaz34/Smart-Logistics-System) · [Team history](https://github.com/Abyaz34/Smart-Logistics-System/commits/dev/)

<img align="right" width="232" src="media/sorting.gif" alt="A Dobot holds a yellow SHJ block at the camera, then places it on the moving conveyor.">

How does a robot decide where a parcel should go? Our team built a miniature sorting station that reads two clues from each block. Its **colour** controls how the station handles it. Its **destination label** determines which way the belt runs.

### My contribution · [Diya Dileep](https://github.com/DIYADILEEP98)

I worked on the **Dobot Magician controller**. I connected the arm’s pickup and inspection sequence to colour detection and text recognition, then used those results to control the drop location and conveyor.

- [Arm control and camera positioning](https://github.com/Abyaz34/Smart-Logistics-System/commit/b126b81c1dc60332bd27c1639fa600db9e8adeb9)
- [OpenCV, EasyOCR and conveyor routing](https://github.com/Abyaz34/Smart-Logistics-System/commit/ad1f2d1b79b4c8bdb7a573598cf6173d373540f2)

<br clear="right">

## Follow the yellow block

In the demo, the arm presents a yellow block marked **SHJ** to the webcam. The controller looks for coloured regions in HSV space, crops a candidate region and checks its text for a destination. The arm places the block on the belt. Yellow selects the slower speed setting and SHJ selects the positive direction.

| Inspection result | Controller decision |
|---|---|
| Red | Move the block to the dedicated red drop location |
| Yellow with a recognised label | Set the belt speed ratio to 0.2 |
| Green with a recognised label | Set the belt speed ratio to 0.5 |
| DXB or SHJ on a routed block | Select direction −1 for DXB or +1 for SHJ |
| No valid routing result | Keep the conveyor stopped |

The clip combines two excerpts from the lab demonstration. It shows one sorting cycle. Measuring recognition accuracy would require repeated trials across colours, labels and lighting conditions.

## Explore the team’s implementation

| Subsystem | What to look for |
|---|---|
| [Dobot controller](src/dobot_final.py) | Serial connection, suction pickup, inspection and belt control |
| [Mobile transport](src/block_transporter.py) | Maqueen movement and transport logic in MakeCode Python |
| [Computer vision](src/block_detection.py) | Webcam detection and confidence checks |
| [Operator dashboard](src/dashboard.py) | Streamlit display of logged activity |

### Hardware notes

Start by reading the controller. It issues movement commands when run. Verify the serial port, camera index, arm coordinates, belt direction and available clearance on your bench before powering the actuators. The coordinates belong to the original lab setup.

## Credits

This portfolio fork documents my contribution to the [original group project](https://github.com/Abyaz34/Smart-Logistics-System). The complete system reflects work by [Abyaz34](https://github.com/Abyaz34), [leomint28](https://github.com/leomint28), [hybachi](https://github.com/hybachi), [DIYADILEEP98](https://github.com/DIYADILEEP98) and the [project contributors](https://github.com/Abyaz34/Smart-Logistics-System/graphs/contributors). The original commit history records individual changes.
