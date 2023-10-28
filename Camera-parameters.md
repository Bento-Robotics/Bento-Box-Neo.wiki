```shell
#Auf Box:
docker exec -it rosHumble /bin/bash
```
```shell
#Im container:
cd colcon_ws/
```

## Config Dateien
```shell
#Kamera - ultraweitwinkel
nano src/TunnelVision/parameters/Driver_Camera.yaml
```
```shell
#Kamera - CV (QR codes)
nano src/TunnelVision/parameters/CV_Camera.yaml
```
> Änderungen durchführen

## Änderungen übernehmen
```shell
colcon build
```

## Starten
```shell
#Kameras starten
ros2 launch TunnelVision start_cameras.launch.py
```