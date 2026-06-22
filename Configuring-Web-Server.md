as mentioned on [Setting up a server](Setting-up-a-server) page, 
there are two websites written in the PHP programming language;
the ``master-site`` which contains a server list and registration; 
and then the ``game-site`` which hosts all flash SWF files;

note; if you want the website to be accessible to the general internet- then you will need a domain name;
and then create subdomains of that domain name for the game site and master-site; eg; (https://hgame1.preloading.dev), (https://hi1.preloading.dev)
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
there are many options for this, and they all are setup in slightly different ways,

if you dont know which one to use, just use nginx;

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
Download apache2 from [Apache Lounge](https://www.apachelounge.com/download/)

## PHP HTTP Server
PHP itself actually includes its own http server inside it, this is primarily for testing but;
you can simply run 

``php -S 0.0.0.0:12323``, inside the ``master-site`` folder;
and then ``php -S 0.0.0.0:12322`` inside the ``game-site``; 

and now you would have, master-site running on :12322, and game-site running on :12323,

and can access them via http://localhost:12323, and http://localhost:12322 respectively;
 
# Configuring PHP Websites
this is how to setup and configure a webserver with PHP to serve the game-site and master-site;

if you are doing the docker setup, you can already access the website on the same local machine at http://localhost:12322 and http://localhost:12323 
however if you want it to be on separate subdomains or separate domains, see the section about setting up a reverse-proxy.

## Download Website files
first you'll need to download the latest version of the website files, they can be found here;
 - [master-site](https://github.com/islehorse/HISP/releases/latest/download/HISP-Web-Master.zip)
 - [game-site](https://github.com/islehorse/HISP/releases/latest/download/HISP-Web-Game.zip)

# Reverse Proxy
if you are using the Docker config then you already have the websites running;
and you simply need to proxy them to your webserver;
