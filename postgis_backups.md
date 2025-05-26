
## Cleanup 2025-05-26

```
- BACKUP_KEEP_DAYS   = 7 -> 2 
- BACKUP_KEEP_WEEKS  = 4 -> 2
- BACKUP_KEEP_MONTHS = 6 -> 4
```

```bash
df -h
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvdb       200G  189G   12G  95% /share
```

```bash
cd /share/postgis_backups
du -hs * | sort -hr
```

```
26G	daily
12G	monthly
8.4G	weekly
0	last
```

```bash
cd daily
ls -latr
sudo rm -f msens-20250518.sql.gz msens-20250519.sql.gz msens-20250520.sql.gz msens-20250521.sql.gz msens-20250522.sql.gz msens-20250523.sql.gz msens-20250524.sql.gz
cd ../weekly
ls -latr
sudo rm -f msens-202517.sql.gz msens-202518.sql.gz msens-202519.sql.gz msens-202520.sql.gz
cd ../monthly
ls -latr
sudo rm -f msens-202412.sql.gz msens-202501.sql.gz
cd /share/postgis_backups
du -hs * | sort -hr
```

```
8.4G	monthly
5.6G	daily
0	weekly
0	last
```

```
df -h
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvdb       200G  157G   44G  79% /share
```

## Rebuild `pgbkups` docker container


```bash
cd server
git pull
docker compose logs pgbkups
docker compose up -d --no-deps --build pgbkups
docker compose logs pgbkups
```
