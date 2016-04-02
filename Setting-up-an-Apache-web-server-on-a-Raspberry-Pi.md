#Setting up an Apache web server on a Raspberry Pi

### INSTALL APACHE
`sudo apt-get install apache2 -y`

### Test the web server
By default, Apache puts a test HTML file in the web folder. This default web page is served when you browse to http://localhost/ on the Pi itself, or http://192.168.1.10 (whatever the Pi's IP address is) from another computer on the network. To find the Pi's IP address, type hostname -I at the command line

### Install PHP
`sudo apt-get install php5 php5-cli libapache2-mod-php5 php5-mysql php5-curl php5-gd php-pear -y`
### Remove index.html
`sudo rm /var/www/html/index.html`
### Add test php file
`sudo nano /var/www/html/index.php`
### and put some PHP content in it:
`<?php echo "hello world"; ?>`
### Go to the same ip and you should get 
`hello world`