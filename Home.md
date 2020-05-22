Home automation based on openhab server.

ToC:
## 1. Purpose, HW
## 2. Setting up Raspberry Pi environment
### set-up Raspbian

download

Win32DiskImager

root -> "ssh" file

SSH... @pi passw: raspberry

sudo raspi-config
password

time + 7->A1 expand filesystem + no serial boot

JAVA:

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 0x219BD9C9

sudo echo 'deb http://repos.azulsystems.com/debian stable main' > /etc/apt/sources.list.d/zulu.list

apt-get update -qq

apt-get install zulu-embedded-8


### SAMBA: http://raspberrywebserver.com/serveradmin/share-your-raspberry-pis-files-and-folders-across-a-network.html

sudo apt-get install samba samba-common-bin

sudo nano /etc/samba/smb.conf

sudo mkdir /mnt/WDHD

lsblk

blkid /dev/sdb2 | awk -F'"' '{print $2}'

-> UUID

sudo nano /etc/fstab  

PARTUUID=fd78a0e1-02  /               ext4    defaults,noatime,commit=300   0       1
	
UUID=896d15c7-168a-39c7-a2c5-d0eea4696a8e /mnt/WDHD hfsplus auto,users,rw,uid=1000,gid=100,umask=0002 0 0  

//192.168.1.1/WD\040MyBook /mnt/WDHD cifs rw,nounix,guest,uid=1000,gid=1000,file_mode=0777,dir_mode=0777 0 0

LABEL=USB /mnt/USB btrfs rw,nosuid,nodev,noexec,noatime,lazytime 0 0

sudo mkfs.btrfs -L USB -f -d single /dev/sdb1

sudo crontab -e # to edit the root crontab

Add a @reboot entry to the crontab. You need a line such as

@reboot (sleep 30; /bin/mount /media/disk1)&

---------------
reduce card write: (check: inotifywait -mr --exclude 0 -e modify,attrib,close_write,move,create,delete /
)

sudo mkdir /mnt/USB/var/log

sudo mv /var/log/ /mnt/USB/var/

sudo ln -s /mnt/USB/var/log /var/log

sudo mkdir /mnt/USB/var/lib

sudo mkdir /mnt/USB/var/lib/openhab2

sudo systemctl stop openhab2.service

sudo mv persistence/ /mnt/USB/var/lib/openhab2/

sudo ln -s /mnt/USB/var/lib/openhab2/persistence/ persistence


http://tuxtrix.blogspot.hu/2014/03/accessing-hfs-partition-from-linux-in.html

sudo apt-get install hfsplus hfsutils hfsprogs

sudo fsck.hfsplus /dev/sda2

sudo umount /mnt/WDHD

sudo mount -o force,rw /dev/sdb2 /mnt/WDHD/

sudo chown -R pi:pi /mnt/WDHD
---------------------------------------------------

Make openhab able to execute commands
https://community.openhab.org/t/beginners-guide-to-an-openhabian-reboot-shutdown-switch/71903
sudo adduser openhab sudo
sudo visudo -f  /etc/sudoers.d/yourfilenamehere
# Allow openhab user to execute shutdown, poweroff, and systemctl commands
openhab   ALL=(ALL) NOPASSWD: /sbin/shutdown, /sbin/poweroff, /sbin/systemctl

---------------------------------------------------

### PLEX
//http://www.htpcguides.com/install-plex-media-server-on-raspberry-pi-2/

sudo apt-get update && sudo apt-get install apt-transport-https -y --force-yes

wget -O - https://dev2day.de/pms/dev2day-pms.gpg.key | sudo apt-key add -
:
sudo apt-get update

sudo apt-get install plexmediaserver -y

----------------------------------------------------
### Transmission

http://www.techjawab.com/2014/08/how-to-install-transmission-on.html

sudo apt-get install transmission-daemon

sudo usermod -a -G pi debian-transmission

sudo nano /etc/transmission-daemon/settings.json

sudo service transmission-daemon reload 


sudo raspi-config    
	-> boot aftern NW

sudo chmod -R g+w Download

sudo chmod -R g+w Downloaded/

sudo chmod -R g+w Torrents/

------------------------------------------------
### spin down hdd: 

http://www.htpcguides.com/spin-down-and-manage-hard-drive-power-on-raspberry-pi/

sudo apt-get install build-essential fakeroot debhelper -y

wget http://sourceforge.net/projects/hd-idle/files/hd-idle-1.05.tgz

tar -xvf hd-idle-1.05.tgz && cd hd-idle

dpkg-buildpackage -rfakeroot

sudo dpkg -i ../hd-idle_*.deb

sudo apt-get install tightvncserver

### VNCBOOT

sudo su

cd /etc/init.d/

...

chmod 755 vncboot

update-rc.d lightdm remove

update-rc.d vncboot defaults

### AIRPRINT

sudo apt-get install avahi-discover

sudo apt-get install cups

sudo usermod -a -G lpadmin pi

----------------------------------------------------
### Frontail

https://github.com/mthenw/frontail

npm i frontail -g

sudo nano /lib/systemd/system/frontail.service 

> 

[Unit]

Description=Frontail: use to have web access on openhab Log

Wants=network-online.target

After=network-online.target

[Service]

Type=simple

User=pi

Group=pi

GuessMainPID=yes

WorkingDirectory=/var/log/openhab2

ExecStart=/usr/local/lib/node_modules/frontail/bin/frontail /var/log/openhab2/events.log /var/log/openhab2/openhab.log

ExecStop=/bin/kill -SIGINT $MAINPID

Restart=on-failure

[Install]

WantedBy=multi-user.target

sudo ln -s /usr/bin/nodejs /usr/bin/node

sudo systemctl daemon-reload

sudo systemctl enable frontail.service

sudo systemctl start frontail.service

sudo systemctl status frontail.service



### OPENHAB2.0

https://docs.openhab.org/installation/linux.html#package-repository-installation

wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | sudo apt-key add -

echo 'deb https://dl.bintray.com/openhab/apt-repo2 stable main' | sudo tee /etc/apt/sources.list.d/openhab2.list

vagy testing: echo 'deb https://dl.bintray.com/openhab/apt-repo2 stable main' | sudo tee /etc/apt/sources.list.d/openhab2.list

vagy snapshot: echo 'deb https://dl.bintray.com/openhab/apt-repo2 testing main' | sudo tee /etc/apt/sources.list.d/openhab2.list 

sudo apt-get install apt-transport-https

sudo apt-get update

sudo apt-get install openhab2

***
Allow startup:

sudo systemctl start openhab2.service

sudo systemctl status openhab2.service

sudo systemctl daemon-reload

sudo systemctl enable openhab2.service

--first start may take up to 15 minutes!

sudo usermod openhab -a -G dialout

Allow serial access

sudo nano /etc/default/openhab

-> JAVA options

-Dgnu.io.rxtx.SerialPorts=/dev/ttyAMA0

...----...
Mysensors:

4.) In the console enter feature:install openhab-transport-serial and feature:install esh-io-transport-mqtt

5.) Download the MySensors binding from >> BINDING DOWNLOAD << http://www.oberfoell.com/openhab2/org.openhab.binding.mysensors-2.3.0-SNAPSHOT.jar

6.) Place the binding in the addons directory. If you installed via apt it is: /usr/share/openhab2/addons/

7.) Optional: Enter log:set DEBUG org.openhab.binding.mysensors and log:tail to receive debug messages

8.) Enter bundle:list in the karaf console to see all installed bundles. You should find "MySensors Binding" and "nrjavaserial" Active.


## 3. Code update and github

/etc/openhab2/

//do changes

git stage *

git commit -m ""

git push origin master

//initial setup

sudo git clone https://github.com/krejcarek/openhab openhab2

## 4. Log-in, Logging

ssh openhab@localhost -p 8101

tail -f /var/log/openhab/openhab.log

Raspberry Pi:

ssh 192.168.100.107 -l pi

check storage space:
df -h
du -sh /*

## 5. Openhab server on AWS

NPM install:

	curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -

	sudo apt-get install -y nodejs

	npm install --save bcrypt-nodejs && npm uninstall --save bcrypt

sudo mkdir /etc/nginx/ssl/

log in:
ssh -l ubuntu -i ~/OpenHAB.pem xxx.xxx.xxx.xxx
