## This module allow urls rewriting. To enable it
`sudo a2enmod rewrite`
## Allow Override
###### The mod-rewrite wil not work correclty if you don’t allow override on the www directory.
`sudo nano /etc/apache2/apache2.conf`
###### And change AllowOverride None to AllowOverride All

```
<Directory /var/www/>
 Options Indexes FollowSymLinks
 AllowOverride All
 Require all granted
</Directory>
```

## Give www-data the ownership of the document root
###### Set owner
`sudo chown -R www-data:www-data /var/www/`

###### Set editing rights
`sudo chmod g+rw -R /var/www`

`sudo chmod g+s -R /var/www`

`sudo a2enmod rewrite`

## Reset your apache server
`sudo /etc/init.d/apache2 restart`