Servos und Mikrocontroller sollen letztendlich unabhängig mit Spannung versorgt werden. Auf dem [servo2040-Board](https://shop.pimoroni.com/products/servo-2040?variant=39800591679571) sind die Spannungsversorgung des Mikrocontrollers (und seiner Peripherie) und der Servos miteinander verbunden. Diese Verbindung lässt sich auftrennen (siehe [Notes](https://shop.pimoroni.com/products/servo-2040?variant=39800591679571)), was ich hier gemacht habe. Nun können die Servos separat über die Klemmbuchse (`EXT`) versorgt werden. Für den Mikrocontroller muss man dann 5V über einen Pfostenstecker (mit `5V` markiert) einspeisen.

> [<img src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" align="left" alt="Drawing" width="32" />](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png) Hinweis: Wenn ein USB-Kabel angeschlossen ist, übernimmt es die Versorgung des Mikrocontrollers (und des `5V`-Pins)! D.h., wenn sowohl Servoakku und USB-Kabel angeschlossen sind, muss man verhindern, dass Strom vom Akku in den USB-Port bzw. vom USB-Port in Richtung Akku fließt.

**Achtung**: Wenn ein USB-Kabel angeschlossen ist, übernimmt es die Versorgung des Mikrocontrollers (und des `5V`-Pins)!

* [Stromversorgung der Servos](https://github.com/teuler/hexbotling/wiki/Stromversorgung#Servos)
* [Stromversorgung der Elektronik](https://github.com/teuler/hexbotling/wiki/Stromversorgung#elektronik)

## Servos

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/servo_power.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/servo_power.png)

Besonders beim Anlaufen ziehen die 12 Servos ordentlich Strom. Zunächst habe ich es naiv mit einem einzelnen 18650-Lithium-Ionen-Akku probiert, dessen Schutzschaltung jedoch beim Starten der Servos sofort ein sprang ... - gut zu wissen, dass die Schaltung funktioniert. Daher habe ich einen zweiten Akku parallel geschaltet (siehe Zeichnung rechts); hiermit laufen die Servos nun zuverlässig.

Abb. 1 - Montage des Spannungswandlers unten hinten.  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/servo_power_pics.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/servo_power_pics.png) |

Zwischen den Akkus und dem Servo-Stromanschluss (`EXT`) des servo2040-Boards, ist ein 5V step-up Spannungswandler geschaltet, der bis zu 8 A liefern kann. Ein Kippschalter, der in den Rahmen des Roboters eingelassen ist, trennt die Akkus vom Spannungswandler (__Abb. 1__).

Die notwendigen Teile sind [hier](https://github.com/teuler/hexbotling/wiki/Werkzeuge-und-Material#material) aufgelistet.

## Elektronik

### Testversion (ferngesteuert)

In der [ferngesteuerten Testversion](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)) des Roboters wird der Einfachheit halber alles über die Servoakkus mit 5V versorgt

---
<p align="center">
<a href="https://github.com/teuler/hexbotling/wiki/K%C3%B6rper">&lt;&lt; Entwicklung des Körpers</a> | <a href="https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)">Testversion (ferngesteuert) &gt;&gt;</a></p>
