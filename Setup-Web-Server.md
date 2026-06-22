as mentioned on [Setting up a server](Setting-up-a-server) page, 
there are two websites written in the PHP programming language;
the ``master-site`` which contains a server list and registration; 
and then the ``game-site`` which hosts all flash SWF files;

note; if you want the website to be accessible to the general internet- then you will need a domain name;
and then create subdomains of that domain name for the game site and master-site;
eg; (https://hgame1.preloading.dev), (https://hi1.preloading.dev)

as instructions to do this would differ for each domain registrar, i am not going to include that.
however if you just want it for testing you can setup a fake domain name in the ``hosts`` file;

# Installing PHP 
first you will need the PHP Programming Language, which is what the website is made using;
if you are already have PHP installed, you can skip this step. otherwise you will need to download PHP

## Windows
You want to download the 'thread-safe' ZIP version
from the [official PHP website](https://www.php.net/downloads.php);

and extract it to somewhere, e.g C:\php

## Linux

### Debian based distros, apt-get
use the following command to install, php, php mysql, and php intl on debian based systems;
```
sudo apt install php php-mysql php-intl
```

# Installing a webserver

Next you will need a web-server to serve the files and actually run the site;
if you already have a webserver installed you can skip this,

there are many options for this, and they all are setup in slightly different ways,
if you do not know what to use, id recommend just using nginx.

## Linux

### Debian based distros, apt-get
#### nginx
```
sudo apt install nginx php-fpm
```

#### apache2
```
sudo apt install apache2 libapache2-mod-php
```

after apache2 is installed, you want to enable the PHP module using
```
sudo a2enmod php
```

## Windows

### nginx
Download nginx [from its official website](https://nginx.org/en/download.html) and extract it somewhere e.g C:\nginx

### apache2
Download apache2 from [Apache Lounge](https://www.apachelounge.com/download/) and extract it somewhere, e.g C:\apache2

# Configuring webserver to use php

first you'll need to download the latest version of the website files, they can be found here;
 - [master-site](https://github.com/islehorse/HISP/releases/latest/download/HISP-Web-Master.zip)
 - [game-site](https://github.com/islehorse/HISP/releases/latest/download/HISP-Web-Game.zip)

and extract them wherever you want to run the webserver from;

## Linux
### nginx
After installing nginx, you should now have a configuration folder at ``/etc/nginx``
in that folder you should have ``sites-enabled`` and ``sites-available``, etc

you want to create two configurations in /etc/nginx/sites-available
one for the master-site, and one for the game-site; 

in this example we will start with the master-site as its a bit easier;
you can do this using any text editor, but for this example we will be using the ``nano`` text editor

replace 'master.islehorse.com' with your own domain name;

```
sudo nano /etc/nginx/sites-available/master.islehorse.com.conf
```

this will open a text editor, inside that place the following text inside of it;

```
server {
        listen 80;
        listen [::]:80;

        access_log /var/log/nginx/master.islehorse.com-access.log;
        error_log /var/log/nginx/master.islehorse.com-error.log;

        root /var/www/master.islehorse.com;

        index index.html index.php;

        server_name master.islehorse.com;

        location / {
                try_files $uri $uri/ =404;
        }

        location ~ \.php$ {
            include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/run/php/php-fpm.sock;
        }
}
```

once again, you should change ``master.islehorse.com`` with your own domain name, 
and also change the ``root, access_log, error_log`` to your preferred paths
e.g we assume that the master-site files are stored in ``/var/www/master.islehorse.com``

now we want to create another one for the game-site;

so once again we will create the config;

```
sudo nano /etc/nginx/sites-available/master.islehorse.com.conf
```

and then add the following text

```
server {
        listen 80;
        listen [::]:80;

        access_log /var/log/nginx/game.islehorse.com-access.log;
        error_log /var/log/nginx/game.islehorse.com-error.log;

        root /var/www/game.islehorse.com;

        index index.html index.php;

        server_name game.islehorse.com;

        location / {
                try_files $uri $uri/ =404;
        }

        location ~ \.php$ {
            include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/run/php/php-fpm.sock;
        }

        location /ws/ {
            proxy_pass http://127.0.0.1:12321/;

            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;

            proxy_read_timeout 86400;
        }
}
```

once again, you should change ``game.islehorse.com`` with your own domain name, 
and also change the ``root, access_log, error_log`` to your preferred paths
e.g we assume that the master-site files are stored in ``/var/www/game.islehorse.com``

also this one contains an extra configuration for handling websockets,
- if you have websocket disabled in the game-server you can remove the /ws/ block here;
- if you are running your hisp game server at a different location, you may want to change the :12321 part,

finally we want to enable the sites, to do this we symlink it from /sites-available into /sites-enabled

```
ln -s /etc/nginx/sites-available/master.islehorse.com.conf /etc/nginx/sites-enabled/
ln -s /etc/nginx/sites-available/game.islehorse.com.conf /etc/nginx/sites-enabled/
```

now you just need to restart the webserver, you can do this by restarting the 'nginx' process;
in systemd-based init systems this is done using
```
systemctl restart nginx
```

## Configuring PHP
You might need to change your PHP config to enable the mysqli, and intl modules;
the php config file can be found at /etc/php/<version>/fpm/php.ini; 
 .. the folder is different for each version of php, your using

to enable mysqli and intl in here, edit php.ini and find the section for all the extensions,
and you want to un-comment 

``extension=mysqli``
and 
``extension=intl``

* to un-comment a line, simply remove the first ';' character at the start,

you may also need to add;
``extension=mysqlnd``

you may need to restart php-fpm, 

in systemd-based init systems this is done via
```
systemctl restart php-fpm
```

## Windows
TODO: explain how to do this on windows

## PHP HTTP Server
PHP itself actually includes its own http server inside it, this is primarily for testing but;
you can simply run 

``php -S 0.0.0.0:12323``, inside the ``master-site`` folder;
and then ``php -S 0.0.0.0:12322`` inside the ``game-site``; 

and now you would have, master-site running on :12322, and game-site running on :12323,

and can access them via http://localhost:12323, and http://localhost:12322 respectively;

# Reverse Proxy
if you are using the Docker config then you already have the websites running;
and you simply need to proxy them to your webserver;
