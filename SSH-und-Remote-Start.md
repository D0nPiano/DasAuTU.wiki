Laptop in AuTU2 einloggen. PW ist: letmeinletmein

Mit ifconfig die IP Adressen von Auto und Laptop auslesen. Im folgenden Teil die Fragezeichen  entsprechend ersetzen.

Folgende Befehle sind beim Start eines jeden Terminalfensters (auch bei neuen Reitern) auszuführen:
	
source exportIP.sh -u pses -p letmein

	Für Laptop:
		export ROS_IP="10.42.0.??"
		export ROS_HOSTNAME="10.42.0.??"
		export ROS_MASTER_URI="http://10.42.0.??:11311/"

	Für Auto:
		sudo su
		export ROS_IP="10.42.0.1"
		export ROS_HOSTNAME="10.42.0.1"
		export ROS_MASTER_URI=http://10.42.0.??:11311

Anschließend roscore auf Laptop starten mit `roscore`, anschließend die nodes ausführen


