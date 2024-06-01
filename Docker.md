### docker-compose
depending on your needs there is a compose file for a complete setup (munkiwebadmin, DB, munkirepo) or one for just munkiwebadmin with a DB.

#### complete setup
check out the docker-compose.prod.repo.yml and change the URL to something usefull for you.
Run docker compose:
```bash
docker-compose up -f docker-compose.prod.repo.yml 
```

#### only munkiwebadmin with DB
check out the docker-compose.prod.yml, change the URL to something usefull for you and also change the munkirepo.
Run docker compose:
```bash
docker-compose up -f docker-compose.prod.yml 
```
