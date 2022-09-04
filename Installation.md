## Install with Docker!

```
curl -sSL https://get.docker.com | sh
pip install docker-compose
```

Ideally  you should use python3/pip3 for docker-compose so if your default python version is <=2 then use `python3 -m pip install docker-compose`

Then, in a directory of your choice (I just use `/home/pi` for wasy access):
```
mkdir onboardpi && cd onboardpi
curl https://raw.githubusercontent.com/bgunson/onboardpi/main/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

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