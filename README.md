# Aerial Drone and Land Robot Collaboration in Maze Navigation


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

