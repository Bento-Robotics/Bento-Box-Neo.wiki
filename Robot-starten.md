# Terminals

## 1. Terminal
**Motorsteuerung**
```shell
# Auf Box:
./enable.sh # entsperrt motorcontroller
docker attach rosHumble  
ros2 launch edu_robot bento-box.launch.py  
```

## 2. Terminal
**USB kameras starten**
```shell
# Auf Box:
docker exec -it rosHumble bash
ros2 launch TunnelVision start_cameras.launch.py
```

## 3. Terminal
**Kameras anzeigen**
```shell
# Auf PC:
rqt
```
*Wenn kein Bild: Plugins > Visualization*

## 4. Terminal
**Steuerung**
```shell
# Für Joystick:
# Auf PC/Box:
ros2 launch edu_robot_control bento_remote_joystick.launch.py
```
```shell
# Für Controller:
# Auf PC/Box:
ros2 launch edu_robot_control bento_remote_gamepad.launch.py
```
*Zum Fahren muss noch enable gedrückt werden*

## 5. Terminal
**QR-code leser**
```shell
# Auf PC/Box:
ros2 launch TunnelVision barcode_reader.launch.py
```


# Commands

## SSH
`ssh nutzer@addresse [command]`  
*Öffnet ein Terminal über eine Netzwerkverbindung*
> **Bsp.**
> ```shell
> # Wlanverbindung
> ssh bento@192.168.47.0
> ```
> ```shell
> # Kabelverbindung
> ssh bento@192.168.55.1
> ```

## Docker Exec
`podman exec [options] CONTAINER [command]`  
*Führt etwas in einem Container aus*  
> Bsp
> ```
> docker exec -it rosHumble bash
> ```
>> `-it` verbindet input und output zu dem befehl im conainer. Ohne das wird der command im Hintergrund ausgeführt  
>> `bash` ist das standard Terminalprogramm

