Installation:

`sudo apt-get install ros-indigo-gmapping`

Starten (bei Simulation)

`rosrun gmapping slam_gmapping scan:=scan`

Optional:
* `odom_frame:="odomNew"` - useless?
* `_delta:=0.1` - Skalierung der Karte
* `map_update_interval:= 2.0` - Kartenupdate Wiederholungsrate
