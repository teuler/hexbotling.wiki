Beim fertigen Roboter soll das servo2040-Board (_Server_) die Steuerung der Servos und die Verabeitung bestimmter Sensoren übernehmen. Ein zweiter Mikrocontroller (_Client_) übernimmt das "Denken" und steuert den Roboter, in dem er einfache Kommandos über die eine serielle Verbindung an das servo2040-Board schickt. 

Um die Bewegungen des Roboters zu optimieren und das Kommando-Protokoll zu entwickeln, habe ich mich zunächst auf eine Testversion konzentriert, bei der die seriellen Kommandos über eine Bluetooth-Verbindung von einem PC geschickt werden. Am PC hängt ein Gamecontroller. Ein das Python-Skript [`hexbotling_remote_bluetooth.py`](https://github.com/teuler/hexbotling/blob/main/code/hexbotling_remote_bluetooth.py) übersetzt Joystick-Bewegungen etc. in Kommandos und schickt sie per Bluetooth direkt an das servo2040-Board.

* [Verkabelung](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#Verkabelung)
* [MicroPython-Code](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#MicroPython-Code)
* [Troubleshooting](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)#Troubleshooting)

## Verkabelung

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png)

* __Spannungsversorgung des Mikrocontrollers__ - Der `5V`-Pin ist mit einem der `(+)`-Pins der Servoleiste verbunden. Eine Schottky-Diode sorgt dafür, dass Strom vom USB-Abschluss in Richtung Servoakkus fließt.

* __Bluetooth-Verbindung__ - Ein Bluetooth-Modul (z.B. [HC-05](https://www.makershop.de/module/kommunikation-module/hc-05-bluetooth/)) wird ebenfalls über die Servoleiste mit Strom versorgt und kommuniziert mit dem Mikrocontroller über die GPIO-Pins `12` (-> `TXD`) und `13` (-> `RXD`). Über diese lässt sich beim rp2040-Controller der UART-Port `0` ansprechen. Das Gegenstück des Moduls ist über ein USB-UART-Interface (z.B. []()) mit einem PC verbunden.

* __LED__ - Eine LED ist über einen Widerstand an `GPIO17` angeschlossen. Sie ist für das Debuggen nützlich, z.B. um zu visualisieren, wann der Roboter ein neues Kommando bekommen hat und wie lange es dauerte, es zu verarbeiten. Hierfür sind die LEDs des servo2040-Boards wegen des Overheads bei deren Ansteuerung nicht gut geeignet.

Abbildung 1 zeigt die Verkabelung des servo2040-Boards (links) und die Nummerierung der Servomotoren des Roboters (rechts).

Abb. 1 - Verkabelung der Testversion des Roboters.  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png) |

## MicroPython-Code

Der MicroPython-Code findet sich im Ordner (`code/micropython-server`)[https://github.com/teuler/hexbotling/tree/main/code/micropython-server].

## Troubleshooting

- Eine sehr nützliche Anleitung zum Paaren und Einstellen von Bluetoothmodulen wie HC-05 findet man [hier](https://wolles-elektronikkiste.de/hc-05-und-hc-06-bluetooth-module).

---
<p align="center">
<a href="https://github.com/teuler/hexbotling/wiki/Stromversorgung">&lt;&lt; Stromversorgung</a></p>
