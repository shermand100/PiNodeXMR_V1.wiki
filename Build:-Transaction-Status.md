![Transaction Status](https://github.com/shermand100/pinode-xmr/blob/master/Screenshots-v0.6.19/transactions.png)

## Transaction Status

### Mempool: Overview

The 'Mempool' field is populated by a text file embedded by html

     <p> <embed src="TXPool_Status.txt" </p>

The file TXPool_Status.txt is populated by bash script '/home/pinodexmr/TXPool-status.sh' calling:

    ./monerod print_pool_stats > /var/www/html/TXPool_Status.txt

This script is called every 60 seconds via crontab

### Transactions Pending: Live

The 'Transactions Pending' field is populated by a text file embedded by html

     <p> <embed src="TXPool-short_Status.txt" </p>

The file TXPool-short_Status.txt is populated by bash script '/home/pinodexmr/TXPool-short-status.sh' calling:

    print_pool_sh > /var/www/html/TXPool-short_Status.txt

This script is called every 60 seconds via crontab