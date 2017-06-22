To install `myturnb` on a _SeeedStudio BeagleBone Green Wireless_, firmware version 2016-05-16, use the following guidelines. These should also be useful on later firmware versions, though the details will likely differ.

Connect to the BBGW by attaching a USB cable to it from your computer, and connect to it using the software recommended in the BBGW documentation. Here we are assuming Linux:

    jcomeau@aspire:~$ screen /dev/ttyACM0 115200

[Login as `root`, no password required]  
Shutdown and remove the services that use ports 80 and 3000.

    root@beaglebone:~# systemctl stop bonescript-autorun.service
    root@beaglebone:~# systemctl stop bonescript.service
    root@beaglebone:~# systemctl disable bonescript.socket
    root@beaglebone:~# systemctl disable bonescript.service
    root@beaglebone:~# systemctl disable bonescript-autorun.service
    root@beaglebone:~# systemctl stop cloud9.socket
    root@beaglebone:~# systemctl stop cloud9.service
    root@beaglebone:~# systemctl disable cloud9.socket
    root@beaglebone:~# systemctl disable cloud9.service

If you haven't already done so, disable tethering momentarily so you can connect to an AP for Internet access:

    root@beaglebone:~# connmanctl
    #connmanctl> tether wifi off
    #connmanctl> enable wifi
    #connmanctl> scan wifi
    #connmanctl> services
    #connmanctl> agent on
    #connmanctl> connect wifi_*_managed_psk  # (where * replaced by actual name)
    #connmanctl> quit

First install `forever` separately because, for some reason I haven't investigated, the `preinstall` script isn't working properly. It would probably be better to utilize the `systemd` method of starting the script but so far I haven't taken the time to write the required configuration files.

    root@beaglebone:~# npm install -g forever

Then install `nginx` before `myturn`, and remove the default site from `sites-enabled`:

    root@beaglebone:~# apt-get update
    root@beaglebone:~# apt-get install nginx
    root@beaglebone:~# rm /etc/nginx/sites-enabled/default
    root@beaglebone:~# npm install -g --unsafe jcomeauictx/myturnb

The `--unsafe` option is necessary because otherwise you will be given the incongruous password prompt for user `nobody` along with a lecture about the use of `sudo`. This happens when using older versions of `npm`.

Now you can reenable the tether, connect your phone to the BeagleBone-xxxx (where xxxx is hexadecimal digits) SSID, and run the application.

    root@beaglebone:~# connmanctl tether wifi on