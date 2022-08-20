* [Stromversorgung der Servos](https://github.com/teuler/hexbotling/wiki/Stromversorgung#Servos)
* [Stromversorgung der Elektronik](https://github.com/teuler/hexbotling/wiki/Stromversorgung#elektronik)

## Servos

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/servo_power.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/servo_power.png)

Besonders beim Anlaufen ziehen die 12 Servos ordentlich Strom. Zunächst habe ich es naiv mit einem einzelnen 18650-Lithium-Ionen-Akku probiert, dessen Schutzschaltung jedoch beim Starten der Servos sofort einsprang (gut zu wissen, dass die Schaltung funktioniert). Daher habe ich einen zweiten Akku parallel geschaltet (siehe Zeichnung rechts); hiermit laufen die Servos nun zuverlässig.

Zwischen den Akkus und dem Servo-Stromanschluss des servo2040-Boards, ist ein 5V step-up Spannungswandler geschaltet, der bis zu 8 A liefern kann. Ein Kippschalter, der in den Rahmen des Roboters eingelassen ist, trennt die Akkus vom Spannungswandler (__Abb. 1__).

Abb. 1 - Montage des Spannungswandlers unten hinten.  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/servo_power_pics.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/servo_power_pics.png) |

Die notwendigen Teile sind [hier](https://github.com/teuler/hexbotling/wiki/Werkzeuge-und-Material#material) aufgelistet.

## Elektronik

### Testversion (ferngesteuert)

(siehe [
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png)
...

Abb. 2 - Stromversorgung des Roboters (ferngesteuerte Version).  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png) |


---
<p align="center">
<a href="https://github.com/teuler/hexbotling/wiki/K%C3%B6rper">&lt;&lt; Entwicklung des Körpers</a> | <a href="https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert)">Testversion (ferngesteuert) &gt;&gt;</a></p>
