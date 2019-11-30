## You need a (micro) sd card containing an installation of noobs
See [https://www.raspberrypi.org/documentation/installation/noobs.md](https://www.raspberrypi.org/documentation/installation/noobs.md)

If you need to connect via WLAN see [https://raspberrypi.stackexchange.com/questions/54789/preconfigure-noobs-for-wifi](https://raspberrypi.stackexchange.com/questions/54789/preconfigure-noobs-for-wifi)
or [https://pi-buch.info/wlan-schon-vor-der-installation-konfigurieren/](https://pi-buch.info/wlan-schon-vor-der-installation-konfigurieren/) (german).

## Create an account
 at [https://beechecker.tk](https://beechecker.tk)
## On your raspberry pi: 
1. Open a terminal (Ctrl+Alt+T)
2. cd /home/pi
3. git clone https://github.com/martintanler/beechecker.git
4. sudo bash ./beechecker/setup.sh
5. python3 ./beechecker
6. sudo apt install gnome-schedule

7. Open startmenu -> system -> scheduled tasks
8. Add new scheduled task (command: python3 ./beechecker/readsensors.py) 

## Visit [https://beechecker.tk](https://beechecker.tk) in order to see your logged data or configure some alarm ;-)



