Welcome to the RaspberryPi_MotionEye wiki!

Here are the links to resources on the web for setting up raspberry Pi Zero W with MotioneyeOs.

This is a collection for myself and others for quick reference, which might save a couple of hours of googling!

Link to MotioneyeOS git page
[Download latest MotioneyeOS](https://github.com/ccrisan/motioneyeos/wiki/Supported-Devices)

SD card formatter [Link to download page](https://www.sdcard.org/downloads/formatter/index.html)

Method 1
[Setting Up the MotionEye OS on the Raspberry Pi Zero W](https://www.hackster.io/BnBe_Club/setting-up-the-motioneye-os-on-the-raspberry-pi-zero-w-828689)

Method 2
[MotionEyeOS Camera Setup on Raspberry Pi Zero W](https://www.arrow.com/en/research-and-events/articles/motioneyeos-camera-setup-on-raspberry-pi-zero-w)

Method 3
[Raspberry Pi Zero W CCTV Camera with motionEyeOS](https://www.raspberrypi-spy.co.uk/2017/04/raspberry-pi-zero-w-cctv-camera-with-motioneyeos/)

Use notepad++ program on windows to generate this file. Make sure you follow all the steps in the following link. 

Best resource on how to generate wpa_supplicant file
[Method to generate wpa_supplicant file](https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf/)

[find country code here](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)

here is the text you need for spa_supplicant.conf 

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
country=GB
update_config=1

network={
ssid="Network"
psk="Password"
}

[link to wpa_supplicant.conf text](https://www.bitsnblobs.com/wp-content/media/fw/diy/e17/wpa_supplicant.conf)

