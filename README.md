# Aerial Drone and Land Robot Collaboration in Maze Navigation

🎥 **[Watch the System Demonstration Video]([https://drive.google.com/file/d/1I0Czvm4suE7p8kEJArUzpm1DQsjGn2l/view](https://drive.google.com/file/d/1I0Czvm4suE7-p8kEJArUzpm1DQsjGn2l/view?usp=sharing))**

## Project Overview
This project demonstrates an autonomous, multi-robot collaborative system designed to solve complex navigation tasks. By combining the overhead perspective of an aerial drone with the ground-level movement of a land robot (TurtleBot3), the system achieves highly efficient maze navigation.

### How It Works
* **Overhead Mapping:** The drone launches, ascends to a fixed altitude, and uses its onboard sensors and cameras to capture a visual layout of the maze. 
* **Data Streaming:** This raw data is streamed in real time to the ground robot to offload heavy computations, which is crucial for resource-constrained aerial systems.
* **Optimized Path Planning:** The ground robot processes the maze layout and uses an optimized $A^*$ search algorithm to plot the shortest path. The pathing logic was explicitly refined to filter out noise, focusing only on critical vectors like exact turns and destination centers to ensure precise physical maneuvering.
* **Coordinated Execution:** The ground robot navigates to target locations and coordinates back-and-forth communication with the drone, signaling it when it is safe to land.

## Installation and Setup
## Directions:  4 consoles/terminals should be opened in the following order:

1 console 
cd labyrinth
export TURTLEBOT3_MODEL=burger
 . /usr/share/gazebo/setup.sh
ros2 launch turtlebot3_gazebo empty_world.launch.py

2 console
cd labyrinth
ros2 launch tello_gazebo demo_track_launch.py

3 console
cd labyrinth/src/drone_racing_ros2/tello_ros/tello_gazebo/src
python3 pathplanner_final.py

4 console
cd labyrinth
source install/setup.bash
cd src/drone_racing_ros2/tello_ros/tello_gazebo/src
python3 tello_final.py 

## Authors and acknowledgment
Jose Ruostetsaari, Santeri Knuutti, Salim Laanaya

