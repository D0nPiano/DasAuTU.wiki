Installation:

sudo apt-get install ros-indigo-gmapping

Starten (bei Simulation)
rosrun gmapping slam_gmapping scan:=scan odom_frame:="odomNew" _delta:=0.1 map_update_interval:= 2.0
