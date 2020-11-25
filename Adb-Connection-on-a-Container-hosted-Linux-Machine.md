## Connect to `adb` from a Linux machine within a Docker Container (with VSCode and Remote Containers).

### 🐧 Linux
On a Linux host machine, you just launch the Docker Container with the privileged argument and the `/dev/bus/usb` volume.
The command looks like this :
```
docker run -ti --privileged -v /dev/bus/usb:/dev/bus/usb -d <container-id>
```