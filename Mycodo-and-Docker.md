This page will detail the most current information related to building Mycodo with Docker.

### Building and Running Mycodo with Docker

If you have Mycodo already running from a standard install, first stop the services with these commands:

```bash
sudo service mycodo stop
sudo service mycodoflask stop
sudo service nginx stop
sudo service influxdb stop
```

Checkout the mycodo_docker branch and install prerequisites (docker, docker-compose):

```bash
git clone https://github.com/kizniche/Mycodo
cd Mycodo
git checkout mycodo_docker
sudo /bin/bash ./mycodo.sh install-dependencies
```

Add your user to the docker group so you can run without root privileges (replacing USER with your user):

```
sudo usermod -aG docker $USER
```

Log out and back in for the changes to take affect, then build:

```
make build
```

Once it's built and running, you can navigate to https://127.0.0.1/ to access the web UI.

### Stop containers

```docker-compose down```

### Start containers again

```docker-compose up -d```

### Stop containers, delete containers and volumes

```docker container stop $(docker container ls -a -q) && docker system prune -a -f --volumes```