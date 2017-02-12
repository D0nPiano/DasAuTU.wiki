#!/bin/bash

sudo sshfs -o allow_other pses@10.42.0.1:/home/pses /media/autu/

gnome-terminal 	--tab --maximize -e "bash -c 'ssh -p letmein 10.42.0.1;exec bash'" \
		--tab --working-directory=/home/pses/catkin_ws \
		--tab --working-directory=/home/pses/catkin_ws/src/autu/autu_control -e "bash -c 'git status;exec bash'" \



