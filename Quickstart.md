## You need a (micro) sd card containing an installation of noobs
See [https://www.raspberrypi.org/documentation/installation/noobs.md](https://www.raspberrypi.org/documentation/installation/noobs.md)

If you need to connect via WLAN see [https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf](https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf/).

## Raspbian Installation
We propose the install rasbpian on your raspberry pi via VNC. A detailed description can also be found on 
[stackexchange.com](https://raspberrypi.stackexchange.com/questions/15192/installing-raspbian-from-noobs-without-display).

### Install raspbian by means of a simple HDMI cable and a monitor
Connect your raspberry to a monitor and boot it. The rest is straightforward :-). 

### Install raspbian by means of VNC-Viewer
VNC-Viewer allows one to remote connect to the raspbarry pi (similar to windows remote desktop). 

1. Download and install [https://www.realvnc.com/de/connect/download/viewer/] (VNC-Viewer)
2. Modify the file recovery.cmdline: add **vncinstall**
`runinstaller quiet ramdisk_size=32768 root=/dev/ram0 init=/init vt.cur_default=1 elevator=deadline sdhci.debug_quirks2=4 vncinstall`

### After setup...
Unfortunately I didn't manage to start my raspberry in vnc mode again. That is, it seems necessary to connect the raspberry to some monitor (TV) by means of a HDMI cable or connect via ssh (this is not covered here)  

(yes I know this is a drawback after having installed noobs via VNC -> if anyone has a better solution, feel free to contact me ;-)). 

#### Enable VNC ... again :-)
1. On your Raspberry Pi, boot into the graphical desktop.
2. Select Menu > Preferences > Raspberry Pi Configuration > Interfaces.
3. Enable VNC.


## Create an account
 at [https://beechecker.tk](https://beechecker.tk)

## On your raspberry pi: 
1. Open a terminal (Ctrl+Alt+T)
2. cd /home/pi
3. git clone https://github.com/martintanler/beechecker.git
4. sudo bash ./beechecker/setup.sh
5. python3 ./beechecker
6. crontab -e
6.1. add the following line at the bottom '*/30 * * * * python3 ./beechecker/readsensors.py #send data in 30 min interval'

7. Open startmenu -> system -> scheduled tasks
8. Add new scheduled task (command: python3 ./beechecker/readsensors.py) 

## Visit [https://beechecker.tk](https://beechecker.tk) in order to see your logged data or configure some alarm ;-)



