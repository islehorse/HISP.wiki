HISP can be installed and setup in multiple ways for many different environments;

please note that HISP as a whole, consists of multiple parts;

- a ``master-site`` .. PHP website, that has registration and server list) (this is equivalent to ``hi1.horseisle.com``
- any number of instnaces of ``HISPd`` (hisp-daemon) .. which manages game state, and implements the horseisle game protocol
- any number of ``game-site``s the game sites website .. that hosts client SWFs, and embeds the game (this is equivilent to ``pinto.horseisle.com``)

and finally these are all connected using a central SQL database; such as ``mariadb``;


# Linux
Instructions on how to setup the server on Linux-based operating systems;

on linux, you can setup using Docker;
or using debian apt-get as a systemd service;
or via manually installing the binary;

## Docker
HISP can be run using Docker; this is an all-in-one solution and is one of the easiest ways to get it running;
as you do not have to worry about the SQL server, or website setup;

first; download the [production docker-compose](https://github.com/islehorse/HISP/blob/master/docker/docker-compose-production.yml)
save it as ``docker-compose.yml``

you can edit this if you need to change e.g external ports; or run multiple servers;
however the docker-compose contains a minimal setup for the following;

```
 1 game-server,
 1 game-site, 
 master site 
 mariadb database
```


Create a file named ".env" and include the following variables;
```
DB_GAME1=game1
DB_WEB=web
DB_USER=horseisle
DB_PASS=test123
```

you can change the DB username and DB password to whatever you want, 
 .. just dont change them _after_ starting the server for the first time, as then the server wont be able to connect;
 the database is isolated and cannot be connected to from outside the container anyway, so dont worry about this too much;


after that; just run 
```
docker compose up -d
```

once that starts up, you should have;

- ``master-site`` on :12323
- ``game-site`` on :12322
- ``HISPd`` on :12321

Continue to:
-> Configuring your server

## Debian package (systemd service)
Install on Ubuntu or Debian via apt:
```
sudo curl https://silica.codes/api/packages/islehorse/debian/repository.key -o /etc/apt/keyrings/forgejo-islehorse.asc
echo "deb [signed-by=/etc/apt/keyrings/forgejo-islehorse.asc] https://silica.codes/api/packages/islehorse/debian debian main" | sudo tee -a /etc/apt/sources.list.d/hisp.list
sudo apt update
```

then install the package using;
```
sudo apt install hisp
```

alternatively, you can directly download the .deb installer package;
- For [x86_64 Debian](https://github.com/islehorse/HISP/releases/latest/download/HISP-Debian64.deb)
- For [ARM64 Debian](https://github.com/islehorse/HISP/releases/latest/download/HISP-DebianARM64.deb)
- For [ARM32 Debian](https://github.com/islehorse/HISP/releases/latest/download/HISP-DebianARM.deb)

this will install, the game server, as a systemd server, it can be run via 
```
systemctl start hisp
```

Continue to:
-> Installing SQL Database

## Manual Install 

Otherwise you can manually download it.
the game server itself is contained within the binary "HISPd" (hisp-daemon)

- For [x86_64 Linux](https://github.com/islehorse/HISP/releases/latest/download/HISP-Linux64.tar.gz)
- For [ARM64 Linux](https://github.com/islehorse/HISP/releases/latest/download/HISP-LinuxARM64.tar.gz)
- For [ARM32 Linux](https://github.com/islehorse/HISP/releases/latest/download/HISP-LinuxARM.tar.gz)

Please note that the following dependencies need to be installed;
```
libgcc-s1
libstdc++6
libc6
zlib1g
libicu
libkrb5
```

if your using systemd as your init system; you can create a systemd service using this;
```
./hispd --install-service
```
however simply running the binary in the background should be enough to run the server;
and it should not need systemd at all.

Continue to:
-> Installing SQL Database

# Windows
Instructions for how to install the server on Windows-based OS;
only manual installation is available for windows, and has to be Windows 7 or newer.

## Manual Install

you can download the HISP daemon for windows here;

- For [32-bit Windows](https://github.com/islehorse/HISP/releases/latest/download/HISP-Win32.zip)
- For [64-bit Windows](https://github.com/islehorse/HISP/releases/latest/download/HISP-Win64.zip)
- For [ARM64 based Windows](https://github.com/islehorse/HISP/releases/latest/download/HISP-WinARM64.zip)

you can start the server by running "HISPd.exe";
.. however it will most likely crash due to incorrect database credentials

Continue to:
-> Installing SQL Database

# MacOS
You really should not try run a server on MacOS,
however builds of HISPd for MacOS are still provided if you want them;

.. you will have to figure out how to run a webserver and database of it yourself however.

## Manual install

the download for HISP daemon for mac can be found here;

- For [INTEL Mac](https://github.com/islehorse/HISP/releases/latest/download/HISP-Mac64.tar.gz)
- For [ARM MAC](https://github.com/islehorse/HISP/releases/latest/download/HISP-MacARM64.tar.gz)
