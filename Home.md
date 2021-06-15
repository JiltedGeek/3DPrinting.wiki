I copied these notes from Chris Riley to use in the future on my 3D printer setups (https://docs.google.com/document/d/1jdKg3TKKCgpyBypux3OFT3LXvJ86DEdELknuPJ74arU/edit). 

He also has a YT video on how to do this: https://www.youtube.com/watch?v=FzpBgEG_ksw&t=86s

Edit the default config:
cd .octoprint
sudo nano config.yaml

  multicam:
    _config_version: 1
    multicam_profiles:
    - URL: http://192.168.1.183/webcam/?action=stream
      isButtonEnabled: false
      name: Webcam 1

Check out the log when you plug the cams in cat /var/log/messages or tail -F /var/log/messages

Oct 11 15:40:35 octotest kernel: [    2.300538] usb 1-1.2: Product: Webcam C170
Oct 11 15:40:35 octotest kernel: [    2.303263] usb 1-1.2: Manufacturer:
Oct 11 15:40:35 octotest kernel: [    2.401468] usb 1-1.4: new high-speed USB device number 5 using dwc_otg
Oct 11 15:40:35 octotest kernel: [    2.745798] usb 1-1.4: New USB device found, idVendor=046d, idProduct=0825
Oct 11 15:40:35 octotest kernel: [    2.745809] usb 1-1.4: New USB device strings: Mfr=0, Product=0, SerialNumber=2
Oct 11 15:40:35 octotest kernel: [    2.745816] usb 1-1.4: SerialNumber: 63EA6580
Oct 11 15:40:35 octotest kernel: [    2.953521] EXT4-fs (mmcblk0p2): re-mounted. Opts: (null)
Oct 11 15:40:35 octotest kernel: [    3.378542] media: Linux media interface: v0.10
Oct 11 15:40:35 octotest kernel: [    3.409531] Linux video capture interface: v2.00
Oct 11 15:40:35 octotest kernel: [    3.496520] uvcvideo: Found UVC 1.00 device Webcam C170 (046d:082b)
Oct 11 15:40:35 octotest kernel: [    3.502453] uvcvideo 1-1.2:1.0: Entity type for entity Processing 2 was not initialized!
Oct 11 15:40:35 octotest kernel: [    3.502485] uvcvideo 1-1.2:1.0: Entity type for entity Extension 6 was not initialized!
Oct 11 15:40:35 octotest kernel: [    3.502507] uvcvideo 1-1.2:1.0: Entity type for entity Camera 1 was not initialized!
Oct 11 15:40:35 octotest kernel: [    3.503011] input: Webcam C170: Webcam C170 as /devices/platform/soc/3f980000.usb/usb1/1-1/1-1.2/1-1.2:1.0/input/input0
Oct 11 15:40:35 octotest kernel: [    4.906220] usb 1-1.4: set resolution quirk: cval->res = 384
Oct 11 15:40:35 octotest kernel: [    4.906861] usbcore: registered new interface driver snd-usb-audio
Oct 11 15:40:35 octotest kernel: [    4.907524] uvcvideo: Found UVC 1.00 device <unnamed> (046d:0825)
Oct 11 15:40:35 octotest kernel: [    4.921662] uvcvideo 1-1.4:1.0: Entity type for entity Extension 4 was not initialized!
Oct 11 15:40:35 octotest kernel: [    4.921679] uvcvideo 1-1.4:1.0: Entity type for entity Extension 6 was not initialized!
Oct 11 15:40:35 octotest kernel: [    4.921689] uvcvideo 1-1.4:1.0: Entity type for entity Extension 7 was not initialized!
Oct 11 15:40:35 octotest kernel: [    4.921700] uvcvideo 1-1.4:1.0: Entity type for entity Processing 2 was not initialized!
Oct 11 15:40:35 octotest kernel: [    4.921709] uvcvideo 1-1.4:1.0: Entity type for entity Extension 3 was not initialized!
Oct 11 15:40:35 octotest kernel: [    4.921719] uvcvideo 1-1.4:1.0: Entity type for entity Camera 1 was not initialized!
Oct 11 15:40:35 octotest kernel: [    4.922100] input: UVC Camera (046d:0825) as /devices/platform/soc/3f980000.usb/usb1/1-1/1-1.4/1-1.4:1.0/input/input1
Oct 11 15:40:35 octotest kernel: [    4.922318] usbcore: registered new interface driver uvcvideo
Oct 11 15:40:35 octotest kernel: [    4.922323] USB Video Class driver (1.1.1)
Oct 11 15:40:35 octotest kernel: [    4.978876] snd_bcm2835: module is from the staging directory, the quality is unknown, you have been warned.
Oct 11 15:40:35 octotest kernel: [    4.985381] bcm2835_alsa bcm2835_alsa: card created with 8 channels
Oct 11 15:40:35 octotest kernel: [    5.250636] usbcore: registered new interface driver brcmfmac
Oct 11 15:40:35 octotest kernel: [    6.262396] uart-pl011 3f201000.serial: no DMA platform data
Oct 11 15:40:36 octotest kernel: [    6.882633] Adding 102396k swap on /var/swap.  Priority:-2 extents:1 across:102396k SSFS
Oct 11 15:40:36 octotest kernel: [    7.009469] IPv6: ADDRCONF(NETDEV_UP): wlan0: link is not ready
Oct 11 15:40:36 octotest kernel: [    7.009490] brcmfmac: power management disabled
Oct 11 15:40:36 octotest kernel: [    7.298439] random: crng init done
Oct 11 15:40:36 octotest kernel: [    7.298461] random: 7 urandom warning(s) missed due to ratelimiting
Oct 11 15:40:36 octotest pi: Starting USB webcam



Now you will need to create udev rules: 

cd /etc/udev/rules.d/
sudo nano 99-usb.rules

SUBSYSTEM=="video4linux", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="0825", ATTRS{serial}=="63EA6580", SYMLINK+="videogreen"
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="082b", ATTRS{devpath}=="1.2", SYMLINK+="videoorange"

now reboot:
sudo reboot now

Use list to looks at your devices:
ls /dev

Backup and copy your webcamd file:

cd /root/bin/
sudo cp webcamd webcamd.old
sudo cp webcamd webcamd2
sudo nano webcamd
sudo nano webcamd2

Change these lines, use whatever res you need, for C270 defaults settings will work:

camera_usb_options="-d /dev/videogreen -r 640x480 -f 10"
camera_http_options="-p 8080"

Line 83, (ctrl c to see what line you are on) I made the code look like this in all the webcamd files. This keeps it from calling the default video source.

# add video device into options
    options="$options"
    #options="$options -d /dev/$device"

Now the second webcam file:
sudo nano webcamd2

camera_usb_options="-d /dev/videoorange -r 640x480 -f 10"
camera_http_options="-p 8081"

Line 83, (ctrl c to see what line you are on) I made the code look like this in all the webcamd files. This keeps it from calling the default video source.

# add video device into options
    options="$options"
    #options="$options -d /dev/$device"
Copy and change the default files:

cd /etc/default/
sudo cp webcamd webcamd2
sudo nano webcamd2

Change these variables, just add a 2:
# Daemon
DAEMON=/root/bin/webcamd2

# Log file to use
LOG=/var/log/webcamd2.log

Copy and change the init.d script:
cd /etc/init.d/
sudo cp webcamd webcamd2
sudo nano webcamd2

Add the 2 here:

#!/bin/sh

### BEGIN INIT INFO
# Provides:          webcamd2
# Required-Start:    $local_fs networking
# Required-Stop:
# Should-Start:
# Should-Stop:
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: webcam2 daemon
# Description:       Starts the OctoPi webcam daemon with the user specified config in
#                    /etc/default/webcamd.
### END INIT INFO

# Author: Gina Haeussge

PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
DESC="Webcam2 Daemon"
NAME="webcamd2"
DAEMON=/root/bin/webcamd2
USER=pi
PIDFILE=/var/run/$NAME.pid
PKGNAME=webcamd2
SCRIPTNAME=/etc/init.d/$PKGNAME
LOG=/var/log/webcamd2.log



Reload daemon:
sudo systemctl daemon-reload

Reload defaults:
sudo update-rc.d webcamd2 defaults

Start webcam 2 :
sudo /etc/init.d/webcamd2 start

Make sure its working:
systemctl status webcamd2.service

â webcamd2.service - LSB: webcam2 daemon
   Loaded: loaded (/etc/init.d/webcamd2)
   Active: active (running) since Sun 2017-12-03 19:33:55 UTC; 25s ago
  Process: 20749 ExecStart=/etc/init.d/webcamd2 start (code=exited, status=0/SUCCESS)
   CGroup: /system.slice/webcamd2.service
           ââ20755 /bin/bash /root/bin/webcamd2
           ââ20777 sleep 30
		   
Make a backup of the HAproxy file
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.old

Edit HAproxy:
sudo nano /etc/haproxy/haproxy.cfg
		
Add this line under frontend public:

frontend public
        bind *:80
        bind 0.0.0.0:443 ssl crt /etc/ssl/snakeoil.pem
        option forwardfor except 127.0.0.1
        use_backend webcam if { path_beg /webcam/ }
        use_backend webcam2 if { path_beg /webcam2/ }
        default_backend octoprint


Add new backend at the end of the file:

backend webcam2
        reqrep ^([^\ :]*)\ /webcam2/(.*)     \1\ /\2
        server webcam1  127.0.0.1:8081
        errorfile 503 /etc/haproxy/errors/503-no-webcam.http

now reboot:
sudo reboot now

Now in the gui in the setting menu update your all your instances add the IP and a 2 to the second instance:
http://192.168.1.183/webcam/?action=stream
http://192.168.1.183/webcam2/?action=stream

	
 
	
		
		

		   
		   








