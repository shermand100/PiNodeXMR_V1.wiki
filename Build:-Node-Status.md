## Node Status

![Node Status](https://github.com/shermand100/pinode-xmr/blob/master/Screenshots-v0.6.19/nodestatus.png)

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