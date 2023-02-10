## Install with Docker!

- Docker - see [optional post-install steps](https://docs.docker.com/engine/install/linux-postinstall/) to manage Docker as a non-root user if desired.
```
curl -sSL https://get.docker.com | sh
```

[Link to Docker images](https://hub.docker.com/u/bgunson)

Then, in a directory of your choice:
```
mkdir onboardpi && cd onboardpi
curl https://raw.githubusercontent.com/bgunson/onboardpi/main/docker-compose.yml > docker-compose.yml
docker compose up -d
```
> Docker Compose should be included with the Docker CLI, however if you have an older version of Docker you can install it specifically using `python3 -m pip install docker-compose` and run OnBoardPi using `docker-comopse` with a hyphen.

If port 80 is taken on your Pi or you wish to use a different one, edit `docker-compose.yml` on line 16:
```
 web:
    image: bgunson/onboardpi-web:latest
    restart: always
    ports: 
      - 4000:8080 # uses Pi's port 4000 for the web GUI, replace left side of mapping with desired port 
```

## Troubleshooting
Check if the containers are running properly. In a terminal on the Pi, cd to the directory where you installed with docker compose and run:

`docker compose ps`

You should see some output like:
```
NAME                COMMAND                  SERVICE            STATUS              PORTS
onboardpi-db-1      "docker-entrypoint.s…"  db                  running            5432/tcp
onboardpi-obd-1    "python3 server.py"      obd                running            0.0.0.0:60000->60000/tcp
onboardpi-web-1    "docker-entrypoint.s…"  web                running            0.0.0.0:80->8080/tcp
```
The web GUI is served by the web container so if it is not running, that could be the reason you are not able to access it. Note my instance is mapping the Pi's port 80 to the containers 8080 so you should be able to get to the web app by opening a browser tab and entering http://localhost - tls is not used so make sure you do not enter 'https'. From TeamViewer/VNC/RDP/or similar you should also use localhost or 127.0.0.1. 

If `docker compose ps` looks good and you still cannot access the web page, run `docker compose logs` and check for noticeable errors. If so, please capture the output and submit it with an issue.

## OBD Adapter not connecting?

To give the OBD-server container access to the serial port the compose file maps the Pi's `/dev` directory to the container's. Serial ports can only be accessed by root users so we need to grant the container access to the OBD adapter's serial port. You can read [this post](https://www.losant.com/blog/how-to-access-serial-devices-in-docker) for more info, but in short:

```
sudo touch /etc/udev/rules.d/99-serial.rules
```
In that file:

For USB adapters add
```
KERNEL=="ttyUSB[0-9]*",MODE="0666"
```

For bluetooth adapters (not tested)
```
KERNEL=="rfcomm[0-9]*",MODE="0666"
```