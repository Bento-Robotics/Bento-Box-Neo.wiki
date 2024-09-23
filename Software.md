# Software
Alle software ist im ROS container, [rosbox](https://github.com/Bento-Robotics/rosbox).
Nur die Konfiguration ist pro Roboter anders.

## Installation
```shell
# Auf roboter:
sudo apt install docker docker-compose git systemd-networkd -y
git clone https://github.com/Bento-Robotics/Bento-Box.git
sudo ./Bento-Box/networking/setup.sh #richtet Netzwerk mit Networkmanager ein
cd Bento-Box/container
docker-compose up #alternativ zuvor `sudo usermod -aG $USER docker` und neu starten machen, sonst braucht dieser Befehl sudo
```


# Parameter ändern
Mit den parameter Dateien kann vieles einstellen.  
z.B. bei über/unterbelichtung der Kameras oder zu wenig drehmoment bei den Motoren
Man findet sie unter [/container/launch-content/parameters/](https://github.com/Bento-Robotics/Bento-Box/blob/main/container/launch-content/parameters/),  
und kann sie am Roboter folgendermaßen ändern:
```shell
nano ~/Bento-Box/container/launch-content/parameters/xxx.yaml
```

## Änderungen übernehmen
Die Dateien im `launch-content` Ordner wird nicht direkt benutzt,  
man muss den container neu starten damit änderungen übernommen werden
```shell
docker restart bento-box-ros
```

---

# LiDAR

## YDLIDAR X4
> "Der Blaue"  

:warning: Da der originale usb adapter kaputt gegangen ist, hängt gerade ein DIY lösungsversuch am LiDAR.
### Software
- [ros2 paket](https://github.com/YDLIDAR/ydlidar_ros2_driver)  
- [SDK](https://github.com/YDLIDAR/YDLidar-SDK)

### Launch
**\*zurzeit nicht installiert\***

---

## YDLIDAR X4
> "Der Schwarze"

### Software
- [wiki](https://github.com/robopeak/rplidar_ros/wiki) *(:warning: wiki ist für ROS1, aber installationsanleitung ist gut)*
- [ros2 paket](https://github.com/Slamtec/rplidar_ros/tree/ros2)

### Launch
```shell
ros2 launch rplidar_ros rplidar_a1_launch.py
```
*funktioniert nur wenn der lidar `/dev/ttyUSB0` ist ⇒ alle usb→uart geräte raus und lidar zuerst einstecken*
