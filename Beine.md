Hier ist das [Video](https://youtu.be/HZH1UBr0M4s) zu diesem Abschnitt.

* [Design](https://github.com/teuler/hexbotling/wiki/Beine#design)
* [Zusammenbau](https://github.com/teuler/hexbotling/wiki/Beine#zusammenbau)
* [Test](https://github.com/teuler/hexbotling/wiki/Beine#erster-bewegungstest)
* [Redesign](https://github.com/teuler/hexbotling/wiki/Beine#Redesign)

## Design

Zuerst wurde ein Modell eines Micro-Servos mit [OpenSCAD](http://openscad.org/) erstellt (__Abb. 1__). Dieses wird später benutzt, um die 3D-Teile "auszuhöhlen", die Servos aufnehmen. D.h. wenn man die Servomaße anpasst, ändern sich diese 3D-Teile automatisch.

Die Bezeichnung der Beinelemente orientieren sich grob am [Insektenbein](https://de.wikipedia.org/wiki/Insektenbein) (__Abb. 1a__); mangels Freiheitsgrade bei diesem Roboterbein hinkt der Vergleich allerdings. _Coxa_ (der Beinansatz bzw. "Hüfte") und _Femur_ ("Oberschenkel") bestehen aus denselben Teilen, nur um 90° um die Beinachse verdreht; diese Teile enthalten die beiden Servos des Beins. _Tibia_ ("Schienenbein") und _Tarsus_ ("Fuß") sind in einem Element zusammengefasst. 

Verbunden werden die Elemente eines Beines mit jeweils einer Klammer, die am Servohorn montiert und auf der anderen Seite von einem Gegenlager - einem Pin mit Kugellager - stabilisiert wird (__Abb. 1b__). Zwei Maschinenschrauben halten die Klammer zusammen.

Abb. 1 - Entwurf eines Beins in OpenSCAD   | |
:--|:--|  
(a) Teile | (b) Komplettes Bein |
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png" align="centre" alt="Drawing" width="440"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png) |[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png" align="centre" alt="Drawing" width="440"/>](https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png) | 

> [<img src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" align="left" alt="Drawing" width="32" />](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png) Hinweis: Das Fußteil wurde nach den ersten Tests umgestaltet (siehe [Redesign](https://github.com/teuler/hexbotling/wiki/Beine#Redesign)).


## Zusammenbau

Zunächst druckt man die [Servohalter](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_coxa_femur_v1.stl) für _Coxa_ und _Femur_, sowie die Teile für zwei Klammern ([oben](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_top_v1.stl), [unten](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_bottom_v1.stl)) und den [Fuß](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_tibia_tarsus_v1.stl). Dazu benötigt man zwei Servos und die Schrauben, die mit dem Servo geliefert werden, außerdem einige M2 Maschinenschrauben inkl. Muttern und zwei Kugellager (__Abb. 2a__). 

Die genauen Bezeichnungen aller Teile sind [hier](https://github.com/teuler/hexbotling/wiki/Werkzeuge-und-Material) aufgelistet.

Der Zusammenbau eines Beins wird im [Video](https://youtu.be/HZH1UBr0M4s) ab Minute 1:30 gezeigt (__Abb. 2b__). Bei den beiden Servos muss das Servohorn einigermaßen mittig aufgesetzt werden, so wie im Video gezeigt. Die Kalibrierung folgt später per Software beim Testen.

Abb. 2 - Zusammenbau   | |
:--|:--|  
(a) Teile | (b) Fertiges Bein |
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png" align="center" alt="Drawing" width="440"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png) | [<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png" align="center" alt="Drawing" width="440"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png) |

> [<img src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" align="left" alt="Drawing" width="32" />](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png) Hinweis: Der _Coxa_-Servo ist nun in den Rahmen des Roboters integriert; d.h. man benötigt den Servohalter nur einmal (für _Tibia_). Die Montage ist ansonsten sehr ähnlich.


## Erster Bewegungstest

Um das Bein rasch zu testen, wurde es an einen [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) angeschlossen. Auf diesem lief die aktuelle [Pimoroni-Version](https://github.com/pimoroni/pimoroni-pico/releases/tag/v1.18.6) der [MicroPython](https://micropython.org/)-Firmware (zu diesem Zeitpunkt v1.18). 

Das Skript [`calibrate_servos.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython/tests/calibrate_servos.py) erleichtern das Einstellen der Servos; auf welche Winkelbereiche und Mittelpunkte die Servos letztlich eingestellt werden hängt von der Aufhängung der Beine am noch zu entwerfenden Rumpf ab und wird in einem späteren Teil beschrieben. Für den ersten Test wurden die Servos zunächst so kalibriert, dass der _Femur_ gerade vom _Coxa_ weg zeigt und _Tibia/Tarsus_ rechtwinklig nach unten gerichtet ist.

Das Skript [`test_leg1.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython/tests/test_leg1.py) bewegt das Bein testweise, wie im [Video](https://youtu.be/HZH1UBr0M4s) ab Minute 6:15 zu sehen ist.

Abb. 3 - Test |  
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png" align="centre" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png) | 


## Redesign

...

Abb. 4 - Bein-Entwürfe im Vergleich   | |
:--|:--|  
(a) Erste Version | (b) Überarbeitete zweite Version |
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png" align="center" alt="Drawing" width="440"/>](https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png) | [<img src="https://github.com/teuler/hexbotling/blob/main/pictures/scad_5a.png" align="center" alt="Drawing" width="440"/>](https://github.com/teuler/hexbotling/blob/main/pictures/scad_5a.png) |

---
Zur [Entwicklung des Körpers](https://github.com/teuler/hexbotling/wiki/K%C3%B6rper) ...