![Node Status](https://github.com/shermand100/pinode-xmr/blob/master/Screenshots-v0.6.19/nodestatus.png)
## Node Status

### Node Version

The 'Node Version' field is populated by a text file embedded by html

     <p> <embed src="node_version.txt" </p>

The file node_version.txt is populated by bash script '/home/pinodexmr/node_version.sh' calling:

    ./monerod version > /var/www/html/node_version.txt

This script is called every 60 seconds via crontab

### Node: Most recent command sent...

The 'Node: Most recent command sent...' field is populated by a text file embedded by html

     <p> <embed src="iamrunning_version.txt" </p>

There are three independent start scripts to begin monerod. One for Clearnet, one for tor and one for Mining:

* /home/pinodexmr/monerod-start.sh
* ~/monerod-start-tor.sh
* ~/monerod-start-mining.sh

At the end of each of these scripts is a line to overwrite the text file 'iamrunning_version.txt' with their respective phrase to be displayed.

### Sync Status

The 'Sync Status' field is populated by a text file embedded by html

     <p> <embed src="Node_Status.txt" </p>

The file Node_Status.txt is populated by bash script '/home/pinodexmr/node-status.sh' calling:

    ./monerod status > /var/www/html/Node_Status.txt

This script is called every 60 seconds via crontab

### Storage Usage

The 'Storage Usage' field is populated by a text file embedded by html

     <p> <embed src="df-h.txt" </p>

The file df-h.txt is populated by bash script /home/pinodexmr/df-h.sh calling:

    df -h / > /var/www/html/df-h.txt

This script is called every 4 hours via crontab

### Temperature

The 'Temperature' field is populated by a text file embedded by html

     <p> <embed src="temp.txt" </p>

The file temp.txt is populated by bash script /home/pinodexmr/temp.sh calling:

    { sudo /opt/vc/bin/vcgencmd measure_temp & echo "Updates every 60 seconds" & date; } > /var/www/html/temp.txt

This script is called every 60 seconds via crontab

### Memory: RAM/Swap-file Usage

The 'Memory' field is populated by a text file embedded by html

     <p> <embed src="free-h.txt" </p>

The file free-h.txt is populated by bash script /home/pinodexmr/free-h.sh calling:

    free -h -w / > /var/www/html/free-h.txt

This script is called every 60 seconds via crontab

### Enable/Disable swap file

On button click the html processes a script function via ajax to run "enable-swap.php.php"

All php files are held local to user 'www-data' at /var/www/html/

The php contains the following to start the systemd service:

     <?php 
     exec("sudo systemctl start enable-swap.service");
     echo "2GB swap-file enabled";
     ?>

Due to permission limits, exceptions are made in the 'sudoers' file (/etc/sudoers) to allow user 'www-data' to execute the 'sudo' command without a password:

(/etc/sudoers) example www-data ALL=(ALL) NOPASSWD: /bin/systemctl start enable-swap.service

With permission granted the systemd service is started. From here in the systemd config the user under which to run the service can be specified:

     [Service]
     ExecStart=/bin/bash enable-swap.sh
     WorkingDirectory=/home/pinodexmr/
     StandardOutput=inherit
     StandardError=inherit
     Type=oneshot
     RemainAfterExit=true
     Restart=no
     User=pinodexmr

The service runs the command `sudo dphys-swapfile swapon`

The swap file size has been pre-configured at 2GB with `sudo nano /etc/dphys-swapfile` and changing `CONF_SWAPSIZE=1000` to `CONF_SWAPSIZE=2000`. Then `sudo dphys-swapfile setup`.

The 'disable' swapfile button works in the same way however the script to simply commands `sudo dphys-swapfile swapoff`