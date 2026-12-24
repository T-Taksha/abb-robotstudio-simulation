# ABB RobotStudio lab exercises

I created these six stations during my robotics coursework to familiarise myself with ABB RobotStudio. I used the virtual ABB IRB 1090 to practise jogging, teaching targets and building motion paths for different tools.

## Exercises

| Station | What to explore |
| --- | --- |
| [01 · IRB 1090 setup and jogging](01_IRB1090_Setup_and_Jogging.rsstn) | Explore the station layout and practise moving individual joints and jogging the robot in a straight line. |
| [02 · Welding tool and target setup](02_Welding_Tool_and_Target_Setup.rsstn) | Position the welding gun relative to a box and inspect five taught targets and the home position. |
| [03 · Box welding path](03_Box_Welding_Path.rsstn) | Follow the BOX path to see how the order of taught targets guides the welding gun around the workpiece. |
| [04 · Six-target welding path](04_Six_Target_Welding_Path.rsstn) | Study how six targets define a tool path on a second workpiece and how the gun is oriented along the path. |
| [05 · Smart gripper pick and place](05_Smart_Gripper_Pick_and_Place.rsstn) | Trace the approach, pick, transfer, drop and retreat positions to see how the gripper moves between locations. |
| [06 · Geometric drawing paths](06_Geometric_Drawing_Paths.rsstn) | Compare the rectangle, triangle and circle paths on the drawing board to see how straight and curved segments form each shape. |

## Opening a station

Download the repository and open a numbered `.rsstn` file in ABB RobotStudio. Start with station 01 to explore the robot, or open station 05 to inspect a complete pick-and-place sequence.

These are simulation exercises. The repository contains individual station files. Depending on your installation, you may need to relink tool or workpiece libraries and configure a compatible RobotWare virtual controller before running a path.
