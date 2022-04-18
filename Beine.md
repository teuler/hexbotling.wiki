Hier ist das [Video](https://youtu.be/HZH1UBr0M4s) zu diesem Abschnitt.

* [Design](https://github.com/teuler/hexbotling/wiki/Beine#design)
* [Zusammenbau](https://github.com/teuler/hexbotling/wiki/Beine#zusammenbau)
* [Werkzeuge](https://github.com/teuler/hexbotling/wiki/Beine#werkzeuge)
* [Material](https://github.com/teuler/hexbotling/wiki/Beine#material)

## Design

Zuerst wurde ein Model eines Micro-Servos mit [OpenSCAD](http://openscad.org/). Dieses wird später benutzt, um die 3D-Teile "auszuhöhlen"; d.h. wenn man die Servomaße anpasst, ändern sich die 3D-Teile, die Servos aufnehmen, automatisch.

Die Bezeichnung der Beinelemente orientieren sich grob am [Insektenbein](https://de.wikipedia.org/wiki/Insektenbein); mangels Freiheitsgrade bei diesem Roboterbein hinkt der Vergleich allerdings. _Coxa_ (der Beinansatz bzw. "Hüfte") und _Femur_ ("Oberschenkel") bestehen aus denselben Teilen, nur um 90° um die Beinachse verdreht; diese Teile enthalten die beiden Servos (pro Bein). _Tibia_ ("Schienenbein") und _Tarsus_ ("Fuß") sind in einem Element zusammengefasst. 

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png)

Verbunden werden die Elemente eines Beines mit jeweils einer Klammer, die am Servohorn montiert wird und auf der gegenüber liegenden Seite von einem Gegenlager stabilisiert wird (ein Pin mit Kugellager). Zwei Maschinenschrauben halten die Klammer zusammen.

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png)

## Zusammenbau


[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png)


[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png)

## Test

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png)

## Werkzeuge

* Für den CAD-Entwurf wurde [OpenSCAD](http://openscad.org/) verwendet, mit dem sich 3D-Objekte mittels einer Skripsprache erstellen lassen.
* Die Prototypen der Teile wurden auf einem [DigiLab 3D45 3D-Drucker](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) von DREMEL gedruckt. Als Filament habe ich ECO-ABS (im Grunde eine Art von PLA) verwendet.

## Material

Bezeichnung | | Teil | mögliche Bezugsquelle
:---|:---|:---|:---
| | | 
J1 | 1x | 2x1 pin male header |

