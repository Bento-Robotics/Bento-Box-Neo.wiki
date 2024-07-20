> [!NOTE]
> Bento-box startet ihre Software automatisch via Docker.
> Alles braucht so ~30sek um vollständig hochzufahren, seid geduldig!
> > WiFi SSID: `Bento Box`  
> > WiFi Password: `BentoBox`  
> > Robot Username: `bento`  
> > Robot Password: `robocup`  

> [!IMPORTANT]
> Der 5V Regler ist zu schwach für die Elektronik,
> und der Hohlstecker hat den falschen Durchmesser auf der Innenseite.  
> Daraus folgt, dass man den Jetson nach einschalten des Hauptschalters mehrfach ein- und aus-stecken muss,  
> bis die grüne LED beim micro-USB Port leuchtet.  
> > In seltenen fällen leuchtet sie obwohl der Jetson nicht startet,  
> > das erkennt man daran, dass das "Bento Box" WLAN nicht erscheint.
 
> [!IMPORTANT]
> `enable.sh` sendet das 5V enable signal, wird aber nicht automatisch aufgerufen.  
> Wegen einem Elektronikfehler wird das Signal ohne konkretes ein/ausschalten parasitär eingeschaltet.  
> Falls der Roboter plötzlich nicht mehr enablet, einmal ausführen!  

# Lanch config ändern
> Um an den gelaunchten Nodes zu basteln,  
> verändere die launch file oder parameter unter `~/bento-box/container/launch-content/`,  
> und restarte den Container mit `docker restart bento-box-ros`.  

# Manueller Override
> Um manuell software zu starten (z.B. beim Test neuer Software),
> halte das autostart-system an.  
> **Vergiss es nicht danach wieder einzuschalten!**
```shell
# Auf Bento-Box:
cd ~/bento-box/container
docker-compose down # software-cotainer stillgelegt

# software test beispiel:
./enable.sh # entsperrt motorcontroller
docker run -it --network=host --privileged --rm rosbox:robot ros2 launch edu_robot bento-box.launch.py # https://github.com/Bento-Robotics/rosbox

# software-cotainer wieder herrichten
cd ~/bento-box/container
docker-compose up
```


# Kameras anzeigen
```shell
# Auf PC:
rqt
```
*Wenn kein Bild: Plugins > Visualization*

# Steuerung
> https://github.com/Bento-Robotics/edu_robot_control/
```shell
# Für Joystick:
# Auf PC/Bento-Box:
ros2 launch edu_robot_control bento_remote_joystick.launch.py
```
```shell
# Für Controller:
# Auf PC/Bento-Box:
ros2 launch edu_robot_control bento_remote_gamepad.launch.py
```
*Zum Fahren muss noch enable gedrückt werden*

# QR-code leser
> https://github.com/bento-Robotics/tunnelvision
```shell
# Auf PC/Bento-Box:
ros2 launch TunnelVision barcode_reader.launch.py
```


# Commands

## SSH
`ssh nutzer@addresse [command]`  
*Öffnet ein Terminal über eine Netzwerkverbindung*
> **Bsp.**
> ```shell
> # Wlanverbindung
> ssh bento@192.168.38.1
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

