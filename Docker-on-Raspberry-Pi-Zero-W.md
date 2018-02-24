# Docker on Raspberry Pi Zero W Tutorial

## Hardware 
* Raspberry Pi Zero W
    * https://www.raspberrypi.org/products/raspberry-pi-zero-w/
* USB to Micro USB Cord
* USB Charger
* USB Micro SD reader for PC

## Instructions
1. Create Raspberry Pi W SD Card
    1. Download RASPBIAN STRETCH LITE OS
        1. https://www.raspberrypi.org/downloads/raspbian/
    1. Install RASPBIAN STRETCH LITE OS
        1. https://www.raspberrypi.org/documentation/installation/installing-images/README.md
    1. Add SSH and Wifi configuration files to Micro SD card
        1. https://howchoo.com/g/ndy1zte2yjn/how-to-set-up-wifi-on-your-raspberry-pi-without-ethernet
            1. Reinsert SD card into your computer
            1. Create and empty **SSH** file  
            1. Create **wpa_supplicant.conf** on the Micro SD card
`country=US`
`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`
`update_config=1`

`network={`
 `ssid="HIVEPIWIFI"`
 `scan_ssid=1`
 `psk="HIVEPIWIFIPASSWORD"`
 `key_mgmt=WPA-PSK`
`}`

    1. Add USB Ethernet to your Raspberry PI
        1. [https://gist.github.com/gbaman/975e2db164b3ca2b51ae11e45e8fd40a](https://gist.github.com/gbaman/975e2db164b3ca2b51ae11e45e8fd40a)
        1. `vi config.txt` 
`dtoverlay=dwc2` on a new line, then save the file.
    1. open up the cmdline.txt. Be careful with this file, it is very picky with its formatting! Each parameter is seperated by a single space (it does not use newlines). Insert modules-load=dwc2,g_ether after rootwait. 
1. Power on the Raspberry Pi
    1. Put the micro SD card into the PI zero
    1. Put the Pi Zero into the its case
    1. Connect the Micro USB cable and power block
    1. Plug the raspberry pi into the wall outlet
1. Log into your Raspberry Pi
    1. Connect your laptop to the wifi network
    1. Log into your raspberry pi via "ssh pi@raspberrypi" from your favorite terminal such as Putty
       1. Username:	pi
       1. Password:     raspberry
       1. Hostname:	raspberrypi.local
    1. Let's confirm the Raspberry Pi is online
       1. `ping -c 4 www.google.com`
1. Let's add software to the Raspberry Pi Zero W
    1. Switch user to root for software installation
       1. `sudo -i`
    1. Update the aptitude software repository
       1. `apt-get update`
    1. Upgrade Raspbian OS
       1. `apt-get upgrade`
    1. install vim
       1. `apt-get install vim`
    1. Install the Python package manager
       1. `apt-get install python-pip `
    1. Install Docker
       1. `curl -fsSL get.docker.com -o get-docker.sh`
       1. `sudo sh get-docker.sh`
       1. `sudo usermod -aG docker pi`
    1. Install docker-compose
       1. `pip install docker-compose`
    1. install git
       1. `apt-get install git`
    1. Reboot the Raspberry Pi (90 seconds)
       1. `reboot`
    1. Confirm docker version
       1. `docker --version`
    1. Confirm docker-compose version
       1. `docker-compose --version`
1. Update the hostname and loopback adapter so your pi is unique on the network
    1. Switch user to root for software installation
       1. `sudo -i`
    1. Edit Hostname
       1. `vi /etc/hostname`
    1. Edit Hosts
       1. `vi /etc/hosts`
    1. Reboot the Raspberry Pi (90 seconds)
       1. `reboot`
1. Initialize Docker SWARM
       1. `docker swarm init`
1. Deploy Helloworldarm Load Balanced Cluster
    1. `git clone https://github.com/bignay2000/helloworldarm.git`
    1. `cd helloworldarm`
    1. `docker stack deploy -c docker-compose.yml helloworld`
1. View helloworld in your web browser
   1. http://raspberrypi.local