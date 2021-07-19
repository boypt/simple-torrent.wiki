# Run SimpleTorrent as docker compose service

``` bash
mkdir simpletorrent && cd simpletorrent

# download the compose
wget https://raw.githubusercontent.com/boypt/simple-torrent/master/docker-compose.yml

# download an example of configure file
wget -O cloud-torrent.yaml https://raw.githubusercontent.com/boypt/simple-torrent/master/example-cloud-torrent.yaml

# heres the download directory
mkdir downloads

# fire it up !
docker-compose up -d

# If anything goes wrong, hit it down
docker-compose down

# or with podman, I prefered
podman-compose up -d
```

Edit the content of `docker-compose.yml` and `cloud-torrent.yaml` to meet your requirements.
