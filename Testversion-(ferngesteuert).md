Beim fertigen Roboter soll das servo2040-Board (_Server_) die Steuerung der Servos und die Verabeitung bestimmter Sensoren übernehmen. Ein zweiter Mikrocontroller (_Client_) übernimmt das "Denken" und steuert den Roboter, in dem er einfache Kommandos über die eine serielle Verbindung an das servo2040-Board schickt. 

Um die Bewegungen des Roboters zu optimieren und das Kommando-Protokoll zu entwickeln, habe ich mich zunächst auf eine Testversion konzentriert, bei der die seriellen Kommandos über eine Bluetooth-Verbindung von einem PC geschickt werden. Am PC hängt ein Gamecontroller. Ein das Python-Skript [`hexbotling_remote_bluetooth.py`](https://github.com/teuler/hexbotling/blob/main/code/hexbotling_remote_bluetooth.py) übersetzt Joystick-Bewegungen etc. in Kommandos und schickt sie per Bluetooth direkt an das servo2040-Board.

* [Verkabelung](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#Verkabelung)

## Verkabelung

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png)

#### Spannungsversorgung des Mikrocontrollers
Der `5V`-Pin ist mit einem der `(+)`-Pins der Servoleiste verbunden. Eine Schottky-Diode sorgt dafür, dass Strom vom USB-Abschluss in Richtung Servoakkus fließt.

#### Bluetooth-Verbindung
Ein Bluetooth-Modul ([HC-05](https://www.makershop.de/module/kommunikation-module/hc-05-bluetooth/] wird ebenfalls über die Servoleiste mit Strom versorgt. 

Abb. 1 - Stromversorgung des Roboters (ferngesteuerte Version).  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png) |


---
<p align="center">
<a href="https://github.com/teuler/hexbotling/wiki/Stromversorgung">&lt;&lt; Stromversorgung</a></p>
