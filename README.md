# Chessmate: Personal Project Portfolio

**Zhiyuan (Julian) Xiang**  
Duke University, Introduction to Robotics and Automation (ECE 383 / ME 555), Fall 2026

Chessmate is a five-person robotics project in which a Kinova Gen3 Lite plays chess against a person on a physical board. An overhead USB webcam observes the board, ROS 2 connects the subsystems, and Stockfish chooses the robot's replies. This repository presents my contributions alongside the shared project code.

**[Team repository](https://github.com/ericwhlu/chessbot)** · **[My original board commit](https://github.com/ericwhlu/chessbot/commit/72e12f8da67dcc4db4d998f3dc8832ede2fef136)** · **[Merged printer-calibration PR #2](https://github.com/ericwhlu/chessbot/pull/2)**

## My contributions

| Area | My work | Connection to the complete system |
| --- | --- | --- |
| Gazebo chessboard integration | Developed the initial 400 × 400 mm board configuration in `chessboard.sdf`, including an 8 × 8 grid with 50 mm squares, visual geometry, and collision geometry. | Provided a shared board representation for early simulation and integration work. |
| Board coordinates and documentation | Wrote `docs/board_setup.md`, documenting the origin, axis directions, square-center coordinates, dimensions, and setup instructions. | Established a consistent reference for converting chess-square names into physical positions. |
| Printable board and calibration | Prepared a printable board PDF, checked physical print dimensions, and developed a printer-compensated version after prints measured 45.5 mm and 51 mm per square. Shared the corrected print for laboratory testing. | Helped align the printed board's dimensions with the geometry assumed by vision and manipulation. |
| Physical workbench setup | Participated in assembling and arranging the tabletop test setup and preparing the board and pieces for laboratory sessions. | Supported testing with the physical board, camera, and robot. |
| Piece-recognition testing | Worked with teammates on camera-based tests using the physical pieces, checking predicted piece types and square locations. | Helped evaluate perception on real objects and connect it with the physical test setup. |
| Coordination and documentation | Clarified available arm and camera hardware with the TA, coordinated laboratory sessions, followed up on integration code, and organized the team writeup for review. | Helped connect the team's separate software and hardware work and prepare the final documentation. |

## Physical robot and tabletop setup

![Kinova Gen3 Lite removing a captured piece from the physical chessboard](docs/real_arm_capture.jpg)

*The team's real-arm demonstration. I participated in the tabletop setup and laboratory testing. The image shows the Gen3 Lite, printed board, colored pieces, and AprilTags during a capture.*

## Piece-recognition testing

![Camera test with physical pieces labeled K, Q, N, P, R, and B on the board](docs/recognition_test.png)

*A recognition test using six physical piece types. The labels show the detector's predictions and scores. I participated in the physical testing and inspection of the results; the vision software was developed collaboratively by the team. This image is one test example, not an aggregate accuracy measurement.*

## Contribution evidence

- **Initial board integration — [commit 72e12f8](https://github.com/ericwhlu/chessbot/commit/72e12f8da67dcc4db4d998f3dc8832ede2fef136):** added `chessboard.sdf`, `docs/Chessbot_400mm_Print.pdf`, and `docs/board_setup.md`. The original commit is credited to the name **Zhiyuan Xiang**; its historical author email was entered incorrectly, so the commit may not link to this GitHub profile.
- **Printing calibration — [PR #2](https://github.com/ericwhlu/chessbot/pull/2), merged into the team repository:** added the printer-compensated V2 PDF and calibration notes. The README conflict was resolved by preserving the current v4 instructions and identifying the older 50 mm-square board separately.
- **Shared integration record — [team system overview](https://github.com/ericwhlu/chessbot/blob/main/docs/SYSTEM_OVERVIEW.md):** describes how the team's components fit together and credits my initial board, coordinate documentation, and hardware clarification work. Physical setup and recognition-testing participation are also described here in my personal contribution account.

## Team demonstration results

The following outcomes belong to the complete team system, as reported in our final paper and project records:

- The real-arm camera game completed **11 moves per side**, including **three captures by the robot**; all 11 robot commands succeeded, with no typed move input during play.
- Earlier real-arm testing completed **22 commands**, covering all six piece types and crowded picks.
- Reach analysis found **54 of 64 squares** reachable on the original 50 mm grid. The final design used **40 mm squares** and reached all **64 squares**.
- Complete games and special-move sequences were tested in simulation. The recorded real-arm game was not played to completion.

These results combine board and piece design, perception, game logic, simulation, and manipulation developed across the team. Full contributor descriptions and evidence locations are in the [system overview](https://github.com/ericwhlu/chessbot/blob/main/docs/SYSTEM_OVERVIEW.md).

## Explore the code

| Resource | Where to find it |
| --- | --- |
| My board geometry and coordinate documentation | [`chessboard.sdf`](chessboard.sdf), [`docs/board_setup.md`](docs/board_setup.md) |
| Original printable 50 mm-square board | [`docs/Chessbot_400mm_Print.pdf`](docs/Chessbot_400mm_Print.pdf) |
| Printer-specific calibration version | [`docs/Chessbot_Printer_Compensated_V2.pdf`](docs/Chessbot_Printer_Compensated_V2.pdf) |
| Final v4 printed sheet, with 40 mm squares | [`docs/Chessbot_480x320mm_True_Size.pdf`](docs/Chessbot_480x320mm_True_Size.pdf) |
| Final real-arm implementation and run instructions | [Team `feature/camera-occupancy` branch](https://github.com/ericwhlu/chessbot/tree/feature/camera-occupancy/ros2_ws/src/chess_brain) |
| Current team setup instructions | [Team README](https://github.com/ericwhlu/chessbot#readme) |

The original 400 mm board and the final 320 mm playing area are different design iterations. Use the dimensions and calibration settings appropriate to the selected board; the printer-compensated PDF is specific to the tested printing conditions.

## What I learned

This project taught me how geometric assumptions become integration requirements. A board that looks correct in simulation still needs accurate print scaling, a clear coordinate convention, camera visibility, and a grasping workspace the arm can actually use. Participating in physical setup and vision tests helped me connect those requirements and understand why documenting dimensions and checking real measurements are essential to a working robot.

### Team

Hao Chen, Atharva Ashish Jog, Eric Lu, Julian Xiang, and David Zeng. This is my personal project portfolio and a fork of the shared team repository.
