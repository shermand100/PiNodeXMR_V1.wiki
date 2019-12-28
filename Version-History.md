**PiNode-XMR version numbers take the UK date format prefixed with release number if needed.** 
_Example: 3.11.18 - would be the 3rd release in the month of November 2018

## 2.12.19

* Monero 0.15.0 update
* Included the "Monero onion block explorer" built in with full features.
* PiNode-XMR now built on Debian Buster for Pi4 support (confirmed)
* New starting "mode" for public connections, using new RPC payment options. (Dormant until next monerod release - needs testing)
* Add weekly crontab to remove growing log files from /home/pinodexmr/.bitmonero
* Addition of 'sed' filter to all status commands to remove unnecessary Monero version readout when printing to web status pages. Should give better user experience to status readout on high CPU load (initial sync)
* Updater improved to readout SHA256 hash of new Monero version before update installed. User confirms (Y/N) hash correct before install. Hash for comparison at getmonero.org
* init.sh (initialisation script) streamlined as some features now handled by updater script.
* user `pi` locked using `sudo passwd --lock pi`

## 0.6.19

* Setup script introduced as default first step for users
* Set default user password + RPC user:password
* Includes Dynamic DNS setup for external connections

## 0.5.19

* Added Mining function to 'Advanced Settings' tab
* Other basic function buttons added to 'Advanced Settings'
* Minor bug fixes:
*  Allow longer for SD partition size increase on first boot
*  Updater moved from click button to webterminal initiation due to requirement of readback to user on progress/errors.
*  Due to monero 0.14.1 update package not being standard, introduction of --strip option for greater flexibility on updates

## 0.4.19

First stable, secure release.