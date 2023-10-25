
```bash
# check before
docker exec -w /etc/caddy caddy cat Caddyfile

# pull latest from Github and restart service
git pull
docker restart caddy

# check after
docker rexec -w /etc/caddy caddy cat Caddyfile

docker logs caddy
```