# The software of the project
The project runs on Aduino and needs a Raspberry PI.  
The Arduino controls temperature sensor, starts the stirring and controls a relais for the heating.  
The Raspberry PI give orders to Arduino via serial USB and exposes a web interface with which you can controls the temperature setting and the time of stirring. 

# Code repository
In the code repository you can find following directories:

bash/  
few scripts that starts the controller and the web interface.

electronics/  
Breadboard description using Fritzing design tool. See: 
https://fritzing.org/ 

ino/  
This directory contains Arduino software that receive commands from the Raspberry PI and controls the hardware.  
The controller is the file com.ino. Others file are experiments and tests.

python/  
Python 3.6 code for the Raspberry PI. Two main programs are:
- brew.py: runs in background (at boot) and give commands to Arduino, and save results in the database.
- brewinglabweb.py: the web interface, that gives you information and graph about temperature and allows you to control the setting of the system.

sql/  
The definition of the database in sqlite.  
https://www.sqlite.org/index.html

