## This module allow urls rewriting. To enable it
`sudo a2enmod rewrite`
## Allow Override
###### The mod-rewrite wil not work correclty if you don’t allow override on the SmartHomeSecuritySystem directory.
`sudo nano /etc/apache2/sites-enabled/000-default.conf`
###### Change AllowOverride None to AllowOverride All

```
<Directory /srv/SmartHomeSecuritySystem/web/LarmWebServer/public>
 Options Indexes FollowSymLinks
 AllowOverride All
 Require all granted
</Directory>
```

## Give www-data the ownership of the document root
###### Set owner
`sudo chown -R www-data:www-data /srv/SmartHomeSecuritySystem/web/`

###### Set editing rights
`sudo chmod g+rw -R /srv/SmartHomeSecuritySystem/web`

`sudo chmod g+s -R /srv/SmartHomeSecuritySystem/web`

## Reset your apache server
`sudo /etc/init.d/apache2 restart`