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
            1. Create and empty **SSH** card  
            1. Create **wpa_supplicant.conf** on the micro sd card
c`ountry=US`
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
        1. vi config.txt 
dtoverlay=dwc2 on a new line, then save the file.
    1. open up the cmdline.txt. Be careful with this file, it is very picky with its formatting! Each parameter is seperated by a single space (it does not use newlines). Insert modules-load=dwc2,g_ether after rootwait. 
1. Power on the Raspberry Pi
    1. Put the micro SD card into the PI zero
b.	Put the Pi Zero into the its case
c.	Connect the Micro USB cable and power block
d.	Plug the raspberry pi into the wall outlet
1. Log into your Raspberry Pi
a.	Connect your laptop to the wifi network
b.	Log into your raspberry pi via "ssh pi@raspberrypi" from your favorite terminal such as Putty
i.	Username:	pi
ii.	Password:        raspberry
iii.	Hostname:	raspberrypi.local
c.	Let's confirm the Raspberry Pi is online
i.	ping -c 4 www.google.com
1. Let's add software to the Raspberry Pi Zero W
a.	Switch user to root for software installation
sudo -i
b.	Update the aptitude software repository
apt-get update
c.	Upgrade Raspbian OS
apt-get upgrade
d.	install vim
apt-get install vim
e.	Install the Python package manager
apt-get install python-pip 
f.	Install Docker
curl -fsSL get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker pi
g.	Install docker-compose
pip install docker-compose
h.	install git
apt-get install git
i.	Reboot the Raspberry Pi (90 seconds)
reboot
j.	Confirm docker version
docker --version
k.	Confirm docker-compose version
docker-compose --version
1. Update the hostname and loopback adapter so your pi is unique on the network
a.	Switch user to root for software installation
sudo -i
b.	Edit Hostname
vi /etc/hostname
c.	Edit Hosts
vi /etc/hosts
d.	Reboot the Raspberry Pi (90 seconds)
reboot
1. Initialize Docker SWARM
docker swarm init
1. Deploy Helloworldarm Load Balanced Cluster
a.	git clone https://github.com/bignay2000/helloworldarm.git
b.	cd helloworldarm
c.	docker stack deploy -c docker-compose.yml helloworld
