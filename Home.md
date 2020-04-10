Welcome to the RaspberryPi_MotionEye wiki!

Here are the resources on the web for setting up raspberry Pi Zero W with MotioneyeOs.

Resources you need 


[Download latest MotioneyeOS](https://github.com/ccrisan/motioneyeos/wiki/Supported-Devices)

[Setting Up the MotionEye OS on the Raspberry Pi Zero W](https://www.hackster.io/BnBe_Club/setting-up-the-motioneye-os-on-the-raspberry-pi-zero-w-828689)

[MotionEyeOS Camera Setup on Raspberry Pi Zero W](https://www.arrow.com/en/research-and-events/articles/motioneyeos-camera-setup-on-raspberry-pi-zero-w)


Use notepad++ program on windows to generate this file. Make sure you follow all the steps in the following link.

[find country code here](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements)

here is the text you need for spa_supplicant.conf 

`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
country=GB
update_config=1

network={
ssid="Network"
psk="Password"
}`

[link to wpa_supplicant.conf text](https://www.bitsnblobs.com/wp-content/media/fw/diy/e17/wpa_supplicant.conf)

