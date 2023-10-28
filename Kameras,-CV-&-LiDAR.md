# Kameras
Kamera software ist im ROS container..
```shell
# Auf Box:
docker exec -it rosHumble /bin/bash
```
..im `colcon_ws` Ordner
```shell
# Im container:
cd colcon_ws/
```

## Config Dateien
Mit den config Dateien kann man die Kameras einstellen.  
z.B. bei über/unterbelichtung
```shell
# Kamera - ultraweitwinkel
nano src/TunnelVision/parameters/Driver_Camera.yaml
```
```shell
# Kamera - CV (QR codes)
nano src/TunnelVision/parameters/CV_Camera.yaml
```

## Änderungen übernehmen
Der code im `src` Ordner wird nicht direkt benutzt,  
man muss neu 'builden' damit änderungen übernommen werden
```shell
colcon build
```

## Starten
Starte beide Kameras mit config-Datei Einstellungen
```shell
#Kameras starten
ros2 launch TunnelVision start_cameras.launch.py
```

---

# LiDAR

## YDLIDAR X4
> "Der Blaue"  

:warning: Da der originale usb adapter kaputt gegangen ist, hängt gerade ein DIY lösungsversuch am LiDAR.
Scheinbar funktioniert es nicht :P
### Software
- [ros2 paket](https://github.com/YDLIDAR/ydlidar_ros2_driver)  
- [SDK](https://github.com/YDLIDAR/YDLidar-SDK)

### Launch
**\*zurzeit nicht installiert\***

---

## YDLIDAR X4
> "Der Schwarze"

Die CJT-ler meinen er sei schlecht.  
Die software ist soweit ich sehe auch sehr seltsam gestaltet.

### Software
- [wiki](https://github.com/robopeak/rplidar_ros/wiki) *(udev rules / chmod brauchen wir nicht)*
- [ros2 paket](https://github.com/Slamtec/sllidar_ros2) *(:warning: bin mir unsicher ob das das richtige ist)*

### Launch
```shell
ros2 launch sllidar_ros2 sllidar_a1_launch.py
```
*funktioniert nur wenn der lidar `/dev/ttyUSB0` ist → alle usb→uart geräte raus und lidar zuerst einstecken*