## You need a (micro) sd card containing an installation of noobs
See [https://www.raspberrypi.org/documentation/installation/noobs.md](https://www.raspberrypi.org/documentation/installation/noobs.md)

If you need to connect via WLAN see [https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf](https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf/).

## Installation
We propose two ways to install rasbpian on your raspberry pi. A detailed description can also be found on 
[stackexchange.com](https://raspberrypi.stackexchange.com/questions/15192/installing-raspbian-from-noobs-without-display)[https://raspberrypi.stackexchange.com/questions/15192/installing-raspbian-from-noobs-without-display].

### Install raspbian by means of VNC-Viewer
VNC-Viewer allows one to remote connect to the raspbarry pi (similar to windows remote desktop). 

1. Download and install [https://www.realvnc.com/de/connect/download/viewer/] (VNC-Viewer)
2. Modify the file recovery.cmdline: add **vncinstall**

`runinstaller quiet ramdisk_size=32768 root=/dev/ram0 init=/init vt.cur_default=1 elevator=deadline sdhci.debug_quirks2=4 vncinstall`


### Install raspbian silently
Without any interaction on boot of the raspberry pi.
1. Modify the file **recovery.cmdline**: add **silentinstall**
`runinstaller quiet ramdisk_size=32768 root=/dev/ram0 init=/init vt.cur_default=1 elevator=deadline sdhci.debug_quirks2=4 silentinstall`

2. Modify 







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



