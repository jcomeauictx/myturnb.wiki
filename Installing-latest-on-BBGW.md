To install `myturnb` on a _SeeedStudio BeagleBone Green Wireless_, firmware version 2017-03-19, use the following guidelines. These should also be useful on later firmware versions, though the details will likely differ.

This is assuming you do *not* already have the latest version on your BBGW,
and we will also assume you have access to a 4GB microSD card, so you don't
have to permanently change your built-in operating system.

Download the image "Jessie IoT (non-GUI) for BeagleBone via microSD card" from https://beagleboard.org/latest-images. It will be an `xz` archive; you may need to install the `xz-utils` package to extract it using `unxz ~/downloads/bone-debian-8.7-iot-armhf-2017-03-19-4gb.img.xz`.

Then plug in your microSD card to your computer. You may need to use a microSD to SDcard adapter, or a microSD to USB adapter. In either case, a new device should appear under /dev, in my case `/dev/sdd`. So to install the image I used the command `sudo dd if=~/downloads/bone-debian-8.7-iot-armhf-2017-03-19-4gb.img of=/dev/sdd`. Then I plugged the microSD card into the BeagleBone's slot.

Connect to the BBGW by attaching a USB cable to its microUSB port, the small
port *under* the board, to the left of the 4 large USB-A ports, from your 
computer; and connect to it using the software recommended in the BBGW 
documentation. Here we are assuming Linux:

    jcomeau@aspire:~$ screen /dev/ttyACM0 115200

Login as `debian`, password `temppwd`, and become root: `sudo su -`. Enter the
password `temppwd` a second time when prompted.

Shutdown and remove the services that use ports 80 and 3000.

    root@beaglebone:~# systemctl stop bonescript-autorun.service
    root@beaglebone:~# systemctl stop bonescript.socket
    root@beaglebone:~# systemctl stop bonescript.service
    root@beaglebone:~# systemctl disable bonescript.socket
    root@beaglebone:~# systemctl disable bonescript.service
    root@beaglebone:~# systemctl disable bonescript-autorun.service
    root@beaglebone:~# systemctl stop cloud9.socket
    root@beaglebone:~# systemctl stop cloud9.service
    root@beaglebone:~# systemctl disable cloud9.socket
    root@beaglebone:~# systemctl disable cloud9.service

Connect to an AP for Internet access:

    root@beaglebone:~# connmanctl
    #connmanctl> scan wifi
    #connmanctl> services
    #connmanctl> agent on
    #connmanctl> connect wifi_*_managed_psk  # (where * replaced by actual name)
    #connmanctl> quit

Install `nginx` before `myturn`, and remove the default site from `sites-enabled`:

    root@beaglebone:~# apt-get update
    root@beaglebone:~# apt-get install nginx
    root@beaglebone:~# rm /etc/nginx/sites-enabled/default
    root@beaglebone: # npm install jomeauictx/myturnb#beta

You will need to edit the configuration file that was installed with myturnb: `nano /etc/nginx/sites-enabled/myturn-beta`. Change the line `listen 80;` to `listen 80 default_server;`. Press the key combination Ctrl and X at the same time; when prompted to save the buffer, hit the `y` key, then the Enter key. Then:

    root@beaglebone:~# systemctl restart nginx

Now you can reenable the tether:

    root@beaglebone:~# connmanctl tether wifi on BeagleBone-MyTurn

Connect your phone to the BeagleBone-MyTurn SSID, and run the application. If you don't see BeagleBone-MyTurn but instead see something like BeagleBone-08BB, use that instead. If it prompts for a password,
the default is `BeagleBone`.

Now check your phone, under Settings | Wifi there should be 3 vertical dots in
the upper-right corner. Touching that should bring up Advanced as one of the
options, and with that you can discover your IP address. Assuming it's 192.168.8.102, you would connect your browser (Chromium or Opera or Dolphin) to 192.168.8.1 (replacing the last octet with a `1`). You should now see the MyTurn app
appear.

If you do not feel any vibrations once the session starts, press the volume-down key. If you see "Alarms only Until you turn off Do Not Disturb" with an option "END NOW", touch "END NOW" and you should start getting the vibration alerts.
