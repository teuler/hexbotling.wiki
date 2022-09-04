Beim fertigen Roboter soll das servo2040-Board (_Server_) die Steuerung der Servos und die Verarbeitung bestimmter Sensoren übernehmen. Ein zweiter Mikrocontroller (_Client_) übernimmt das "Denken" und steuert den Roboter, in dem er einfache Kommandos über die eine serielle Verbindung an das servo2040-Board schickt. 

Um die Bewegungen des Roboters zu optimieren und das Kommando-Protokoll zu entwickeln, habe ich mich zunächst auf eine Testversion konzentriert, bei der die seriellen Kommandos über eine Bluetooth-Verbindung von einem PC geschickt werden. Am PC hängt ein Gamecontroller. Das Python-Skript [`hexbotling_remote_bluetooth.py`](https://github.com/teuler/hexbotling/blob/main/code/hexbotling_remote_bluetooth.py) übersetzt Joystick-Bewegungen etc. in Kommandos und schickt sie per Bluetooth direkt an das servo2040-Board.

* [Verkabelung](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#Verkabelung)
* [MicroPython-Code](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#MicroPython-Code)
* [Fernsteuerung mit Gamecontroller](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#Fernsteuerung-mit-Gamecontroller)
* [Troubleshooting](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#Troubleshooting)

## Verkabelung

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png)

* __Spannungsversorgung des Mikrocontrollers__ - Der `5V`-Pin ist mit einem der `(+)`-Pins der Servoleiste verbunden. Eine Schottky-Diode sorgt dafür, dass kein nennenswerter Strom vom USB-Abschluss in Richtung Servoakkus fließt.

* __Bluetooth-Verbindung__ - Ein Bluetooth-Modul (z.B. [HC-05](https://www.makershop.de/module/kommunikation-module/hc-05-bluetooth/)) wird ebenfalls über die Servoleiste mit Strom versorgt und kommuniziert mit dem Mikrocontroller über die GPIO-Pins `12` (-> `TXD`) und `13` (-> `RXD`). Über diese lässt sich beim rp2040-Controller der UART-Port `0` ansprechen. Das Gegenstück des Moduls ist über ein USB-UART-Interface (["FTDI-Adapter"](https://de.wikipedia.org/wiki/FTDI)) mit dem PC verbunden.

* __LED__ - Eine LED ist über einen Widerstand an `GPIO17` angeschlossen. Sie ist für das Debuggen nützlich, z.B. um zu visualisieren, wann der Roboter ein neues Kommando bekommen hat und wie lange es dauerte, es zu verarbeiten. Hierfür sind die LEDs des servo2040-Boards wegen des Overheads bei deren Ansteuerung nicht gut geeignet.

Die Verkabelung des servo2040-Boards und die Nummerierung der Servomotoren des Roboters sind unten dargestellt (__Abb. 5.1__).

Abb. 5.1 - Verkabelung der Testversion des Roboters.  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png) |

## MicroPython-Code

Der MicroPython-Code findet sich im Ordner [`code/hexbotling`](https://github.com/teuler/hexbotling/tree/main/code/hexbotling). Wenn [`main.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/main.py) automatisch startet, bringt es den Roboter in eine neutrale Position und wartet auf Kommandos via `UART0`. Eintreffende Kommandos werden verarbeitet; der Roboter antwortet mit einer Statusmeldung (`CMD_STA`).  

Der aktuelle Satz von Kommandos ist in [`hbxl_global.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/hxbl_global.py) beschrieben:
```
CMD_NONE            = const(0)
# Nothing to do, no parameters
#
CMD_STOP            = const(1)
# Stop the robot immediately, no parameters
#
CMD_MOVE            = const(2)
# Move robot; direction and velocity depends on the parameters:
# `dir`:   with `dir` < 0 a left and `dir` > 0 a right turn, and `dir` size
#          giving the turning strength (0 <= |`dir`| <= 100)
#          e.g. 100=turn in place, 20=walk in a shallow curve).
# `vel`:   with 1 <= `vel` <= 125 and `vel` == 50 normal velocity
# `rev`:   1=reverse movement, 0=normal
# `lift`:  leg lift in [°]
#
# CMD_STA             = const(20)
# Acknowledge command and return status:
# `cmdID`: ID of last received command
# `sLoad`: Current servo load in [A*10]
# 'sVolt': Voltage of servo battery in [V*10]
#
# CMD_POWER_DOWN      = const(99)
# Bring legs in resting position and power down
#
```

Zentral für den Austausch von Nachrichten (Kommandos und Statusmeldungen) ist das Modul [`messenger.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/robotling_lib/misc/messenger.py). Es stellt die Klasse `Messenger` in einer Version für MicroPython (`MessengerUART`) und einer für Standard-Python (`MessengerCOM`) zur Verfügung. Diese verpackt eine Liste von nummerischen Parametern in eine ASCII-kodierte Repräsentation, die robust und schnell über eine serielle Verbindung verschickt werden kann. 

## Fernsteuerung mit Gamecontroller

Die Fernsteuerung ermöglicht ein Python-Skript ([`hexbotling_remote_bluetooth.py`](https://github.com/teuler/hexbotling/blob/main/code/hexbotling_remote_bluetooth.py)), das auf einen PC läuft. Es ist unter Windows getestet, sollte aber auch unter anderen Betriebssystemem laufen. Benötigt wird außer den oben genannten Bluetooth-Modulen und dem FTDI-Adapter ein [pygame](https://www.pygame.org/wiki/GettingStarted)-kompatiblen PS3 Controller (z.B. [diesen](https://www.amazon.de/gp/product/B07J4G4L5T/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)). 

Das Folgende findet in einer Shell (z.B. Powershell) statt:

1. Das Python-Skript benötigt [`numpy`](https://numpy.org/) und [`pygame`](https://www.pygame.org/wiki/GettingStarted); diese Pakete muss man installieren, falls nicht schon vorhanden.

   ```
   pip install numpy, pygame
   ```
2. Man wechselt in das Verzeichnis, in dem das Skript liegt. Dort müssen sich auch die Ordner `modules` und `hexbotling` befinden, auf die das Skript zugreifen muss. 

3. Das Skript wird mit folgender Zeile gestartet, wobei `-p 7` die Nummer des COM-Ports angibt, an dem das Bluetooth-Modul über den FTDI-Adapter hängt (siehe oben).
   ```
   python .\hexbotling_remote_bluetooth.py -p 7
   ```

   Wenn sowohl ein Gamecontroller und der COM-Port gefunden wurde, und auch der Kontakt mit dem Roboter hergestellt werden konnte, sieht man folgenden Ausgabe in der Shell:

   ```
   Remote control for Hexabotling via BT (v0.2.0.0)
   Opening COM port ... COM7 open w/ 115200 Bd.
   Pinging server ...
   Server responded.
   Checking for joystick ... Joystick found.
   Ready.
   ```

   In der REPL (d.h. auf der Roboterseite), sollte man folgendes sehen:

   ```
   >>> 
   MPY: soft reboot
   Hexbotling server (servo2040 board, software v0.1.0.0) w/ MicroPython 1.19.0 (rp2)
   Initializing ...
   [        GUID] robotling_e6609103c33b9e26         
   Initializing walk engine ...
   [        INFO] LED array ready.                   
   [        INFO] Analog sensors ready.              
   [        INFO] Servo battery = 5.05 V             
   [        INFO] Servo manager ready                
   [        INFO] Gait set to `tripod2`              
   ... done.
   [        INFO] Walk engine co-uses core 0.        
   [        INFO] 31% of 188kB RAM used (112496 bytes freed).
   [        INFO] UART0 open w/ 115200 Bd.           
   [        INFO] Wait for ping from server ...      
   [        INFO] Client responded.                  
   Ready.
   Entering loop ...
   ```

   Nun kann man den Roboter mit dem Gamecontroller steuern. Eine Übersicht über die Befehle zeigt der Knopf "A".

## Troubleshooting

- Eine sehr nützliche Anleitung zum Paaren und Einstellen von Bluetoothmodulen wie HC-05 findet man [hier](https://wolles-elektronikkiste.de/hc-05-und-hc-06-bluetooth-module). Es kann etwas dauern, bis sich die Bluetooth-Module gefunden haben, also etwas warten und nicht gleich die Konfiguration verändern wollen.
- Wenn `hexbotling_remote_bluetooth.py` den COM-Port nicht findet, muss man schauen, ob nicht ein anderes Programm diesen blockiert (z.B. das `pymakr`-PlugIn in Atom).

---
<p align="center">
<a href="https://github.com/teuler/hexbotling/wiki/Stromversorgung">&lt;&lt; Stromversorgung</a></p>
