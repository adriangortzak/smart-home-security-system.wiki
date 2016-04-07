To set a static IP address we have to modify the dhcpcd.conf file. 
### The correct way now is then
`sudo nano /etc/dhcpcd.conf`

### And at the end of the file add

- interface eth0
- static ip_address=192.168.0.10/24
- static routers=192.168.0.1
- static domain_name_servers=8.8.8.8