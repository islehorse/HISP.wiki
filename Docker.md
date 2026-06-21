download the docker compose here; https://github.com/islehorse/HISP/blob/master/docker/docker-compose-production.yml
rename it "docker-compose.yml"

create a file named ".env" and include the following
```
DB_GAME1=game1
DB_WEB=web
DB_USER=horseisle
DB_PASS=test123
```

after that; just run 
```
docker compose up -d
```

this docker compose is an all-in-one solution containing the game server, the 'server list' website, and the 'game site' site; 

```
master-site: localhost:12323
game-site: localhost:12322
hispd: localhost:12321
```