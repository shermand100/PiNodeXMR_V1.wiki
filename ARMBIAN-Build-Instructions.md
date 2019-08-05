![PiNode-XMR logo](https://github.com/shermand100/pinode-xmr/blob/master/Screenshots-v0.6.19/PiNode-XMR%20logo.jpg)

### [Development] Generic Armbian Build Instructions

## User setup:

On booting your Armbian OS for the first time you'll be prompted to create a username. This user should be called `pinodexmr`

## Dependencies

The following dependencies are required:

`sudo apt-get install apache2 php7.0 libapache2-mod-php7.0 mysql-server mysql-client php7.0-mysql git screen shellinabox tor tor-arm fail2ban ufw dialog`

## Security of SSH

Edit:
*(Save changes in the 'nano' editor with `ctrl+o`. Exit the editor with `ctrl+x`)*

`sudo nano /etc/ssh/sshd_config`

* Disable root login
* Only user `pinodexmr` allowed login

## Disable IPv6

Edit:

`sudo nano /boot/cmdline.txt`

and add `ipv6.disable=1` to the file

## Copy files from the **ODROID** branch of the repository

Copy all files from the repository onto your device in the same paths as they are shown (Except screenshots). This will give you your crontabs, sudoers file, systemd services and then the bulk of the files are held in /home/pinodexmr and /var/www/html etc.

## Auto-start the node on boot

Edit:

`sudo nano /etc/rc.local`

And add `su pinodexmr -c '/home/pinodexmr/boot.sh >> /home/pinodexmr/error.log 2>&1 &'`  before the line `exit 0`

## UFW (Uncomplicated firewall) Setup:

* sudo ufw allow 80
* sudo ufw allow 8081
* sudo ufw allow 443
* sudo ufw allow 18080
* sudo ufw allow 18081
* sudo ufw allow 4200
* sudo ufw allow 22
* sudo ufw enable

## Create 2GB Swapfile

Edit:

`sudo nano /etc/dphys-swapfile` and find `CONF_SWAPSIZE=1000`. Change it to `CONF_SWAPSIZE=2000`. Save and exit. Then enable the changes with `sudo dphys-swapfile setup`.

