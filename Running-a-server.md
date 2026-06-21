HISP can be installed and setup in multiple ways, depending on what you need;
# Linux
instructions on how to setup the server on Linux OS 
## Docker
HISP can be run using Docker; 
first; download the [production docker-compose](https://github.com/islehorse/HISP/blob/master/docker/docker-compose-production.yml)
rename it "docker-compose.yml"

create a file named ".env" and include the following variables;

```
DB_GAME1=game1
DB_WEB=web
DB_USER=horseisle
DB_PASS=test123
```

you can change the DB username and DB password to whatever you want, just dont change them _after_ starting the server for the first time;

after that; just run 
```
docker compose up -d
```

and once that starts up, the 'server list' website, and the 'game site' site; and game server itself should now be running; at the following places;
```
master-site: localhost:12323
game-site: localhost:12322
hispd: localhost:12321
```

## Debian apt-get (systemd service)
Install on Ubuntu or Debian via APT:
```
sudo curl https://silica.codes/api/packages/islehorse/debian/repository.key -o /etc/apt/keyrings/forgejo-islehorse.asc
echo "deb [signed-by=/etc/apt/keyrings/forgejo-islehorse.asc] https://silica.codes/api/packages/islehorse/debian debian main" | sudo tee -a /etc/apt/sources.list.d/hisp.list
sudo apt update
```

you can configure your server in ``/etc/hisp/server.properties``

and start the server using `systemctl start hisp`