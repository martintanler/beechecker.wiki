## Quickstart

1. Create an account at [https://beechecker.tk](https://beechecker.tk)
2. On your raspberry pi: 
* Open a terminal (Ctrl+Alt+T)
* cd /home/pi
* git clone https://github.com/martintanler/beechecker.git
* sudo bash setup.sh
* python3 ./beechecker
* sudo apt install gnome-schedule

* Open startmenu -> system -> scheduled tasks
* Add new task with command: python3 ./beechecker/readsensors.py

3. Visit [https://beechecker.tk](https://beechecker.tk) in order to see your logged data or configure some alarm ;-)



