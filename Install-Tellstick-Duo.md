# Installing tellstick duo drivers on Raspbian

First of all we should update our packet lists and optionally our packages:

`sudo apt-get update`

`sudo apt-get dist-upgrade`

## Add Telldus repo to our list:

`sudo sh -c 'echo "deb http://download.telldus.com/debian/ stable main" >> /etc/apt/sources.list'`

Add the key for the Telldus repository:

`sudo apt-key adv --fetch-keys http://download.telldus.se/debian/telldus-public.key`

Again we update the package list with our newly added Telldus repo:

`sudo apt-get update`

## Install tellstick drivers:

`sudo apt-get install -y telldus-core libftdi1`

And you are done! 

## Verify installtion
Verify that the tellstick duo is detected, plug it into an usb port and run:

`lsusb | grep Telldus`

also verify that the daemon is running:

`/etc/init.d/telldusd status`
If it is not started you can start it with:

`/etc/init.d/telldusd start`

lastly verify that the module is loaded:
`lsmod | grep ftdi_sio`