_`docker compose` v2 vs `docker-compose` V1_

* [Migrate to Compose V2 | Docker Docs](https://docs.docker.com/compose/migrate/)
  > From July 2023 Compose V1 stopped receiving updates. It’s also no longer available in new releases of Docker Desktop.
* [Install Docker Engine on Ubuntu | Docker Docs](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

```bash
docker --version
# Docker version 24.0.5, build 24.0.5-0ubuntu1~22.04.1

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# install the latest version
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

docker --version
# Docker version 24.0.6, build ed223bc

sudo systemctl start docker
sudo systemctl enable docker

docker compose version
# Docker Compose version v2.21.0
docker-compose version
# docker-compose version 1.29.2, build unknown
# docker-py version: 5.0.3
# CPython version: 3.10.12
# OpenSSL version: OpenSSL 3.0.2 15 Mar 2022

sudo apt-get remove docker-compose-plugin
```

```bash
cd ~/server
docker compose up -d
```