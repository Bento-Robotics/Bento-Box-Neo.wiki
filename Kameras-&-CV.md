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