#SETTING UP AN APACHE WEB SERVER ON A RASPBERRY PI

##INSTALL APACHE
`sudo apt-get install apache2 -y`
##Test the web server
By default, Apache puts a test HTML file in the web folder. This default web page is served when you browse to http://localhost/ on the Pi itself, or http://192.168.1.10 (whatever the Pi's IP address is) from another computer on the network. To find the Pi's IP address, type hostname -I at the command line