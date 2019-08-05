![PiNode-XMR web terminal](https://github.com/shermand100/pinode-xmr/blob/master/Screenshots-v0.6.19/webterminal-first.png)

## Web Terminal

The Web Terminal is powered by 'Shell in a Box'

> Shell In A Box implements a web server that can export arbitrary command line tools to a web based terminal emulator. This emulator is accessible to any JavaScript and CSS enabled web browser and does not require any additional browser plugins.

[https://github.com/shellinabox/shellinabox](https://github.com/shellinabox/shellinabox)

And is build via the readme Debian instructions.

This produces the interface on port :4200 which is allowed as an exception in the UFW firewall.

#### Notes:

Debian Jessie (onto which the PiNode-XMR is built) the default openssl package does not include the utilities necessary for Shell-in-a-box to generate self-signed certificates. Upgrading openssl to install a version of the tools that support certificate creation is on this project to-do list.

Again it should be noted that SSH security settings are configured that:

* Root login is disabled
* Only allowed user is 'pinodexmr'
* fail2ban is in it's default configuration. Unlimited connection attempts are allowed from local hosts (127.0.0.1). Unauthorised attempts from external connections result in a 600 second/10 minute IP ban. (For 3 unsuccessful login attempts within 10 minutes).