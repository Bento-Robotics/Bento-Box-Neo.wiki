```
#Auf Box:
docker exec -it rosHumble /bin/bash
```
```
#Im container:
cd colcon_ws/
```

## Config Dateien
```
#Kamera - ultraweitwinkel
nano src/TunnelVision/parameters/Driver_Camera.yaml
```
```
#Kamera - CV (QR codes)
nano src/TunnelVision/parameters/CV_Camera.yaml
```
> Änderungen durchführen

## Änderungen übernehmen
```
colcon build
```

## Starten
```
#Kameras starten
ros2 launch TunnelVision start_cameras.launch.py
```