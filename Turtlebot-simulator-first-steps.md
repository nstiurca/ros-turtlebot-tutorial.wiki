This page describes how to get the Turtlebot simulator up and running. This is based loosely on [a tutorial from turtlebot.com](http://learn.turtlebot.com/2015/02/01/28/).

First, make sure you have `ros-indigo-desktop-full` installed (or at least `ros-indigo-desktop`). Then, you also need

    sudo apt-get install ros-indigo-turtlebot-apps ros-indigo-turtlebot-rviz-launchers ros-indigo-turtlebot-gazebo

Hopefully that worked, so fire up the simulator from a terminal

    roscore &
    export TURTLEBOT_GAZEBO_WORLD_FILE=/opt/ros/indigo/share/turtlebot_gazebo/worlds/playground.world
    roslaunch turtlebot_gazebo turtlebot_world.launch