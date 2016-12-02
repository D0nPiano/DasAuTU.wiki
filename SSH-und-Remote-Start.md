Laptop in AuTU2 einloggen. PW ist: letmeinletmein

Mit ifconfig die IP Adressen von Auto und Laptop auslesen. Im folgenden Teil die Fragezeichen  entsprechend ersetzen.

Folgende Befehle sind beim Start eines jeden Terminalfensters (auch bei neuen Reitern) auszuführen:
	
source exportIP.sh -u pses -p letmein

	Für Laptop:
		Im Skriptordner vom exportIP-Skript folgeneden Befehl ausführen:
		source ./exportIp.sh -u pses -p letmein
		**Abkürzung:** in .bashrc file ganz unten "source /home/pses/exportIP.sh" hinzufügen

	Für Auto (*.59 ggf. durch Laptop IP-Adresse ersetzen):
		sudo su
		source ./exportCarIp.sh 10.42.0.59 -u root -p letmein

Anschließend roscore auf Laptop starten mit `roscore`, anschließend die nodes ausführen

	Für Laptop:
		roslaunch autu_control network_car.launch

	Für Auto (*.59 ggf. ersetzen):
		roslaunch autu_control network_laptop.launch 

### Veraltete Version

	Für Laptop:
		export ROS_IP="10.42.0.??"
		export ROS_HOSTNAME="10.42.0.??"
		export ROS_MASTER_URI="http://10.42.0.??:11311/"

	Für Auto:
		export ROS_IP="10.42.0.1"
		export ROS_HOSTNAME="10.42.0.1"
		export ROS_MASTER_URI=http://10.42.0.??:11311

