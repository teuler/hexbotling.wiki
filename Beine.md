Hier ist das [Video](https://youtu.be/HZH1UBr0M4s) zu diesem Abschnitt.

* [Design](https://github.com/teuler/hexbotling/wiki/Beine#design)
* [Zusammenbau](https://github.com/teuler/hexbotling/wiki/Beine#zusammenbau)
* [Werkzeuge](https://github.com/teuler/hexbotling/wiki/Beine#werkzeuge)
* [Material](https://github.com/teuler/hexbotling/wiki/Beine#material)

## Design

Zuerst wurde ein Modell eines Micro-Servos mit [OpenSCAD](http://openscad.org/) erstellt. Dieses wird später benutzt, um die 3D-Teile "auszuhöhlen", die Servos aufnehmen. D.h. wenn man die Servomaße anpasst, ändern sich diese 3D-Teile automatisch.

Die Bezeichnung der Beinelemente orientieren sich grob am [Insektenbein](https://de.wikipedia.org/wiki/Insektenbein); mangels Freiheitsgrade bei diesem Roboterbein hinkt der Vergleich allerdings. _Coxa_ (der Beinansatz bzw. "Hüfte") und _Femur_ ("Oberschenkel") bestehen aus denselben Teilen, nur um 90° um die Beinachse verdreht; diese Teile enthalten die beiden Servos des Beins. _Tibia_ ("Schienenbein") und _Tarsus_ ("Fuß") sind in einem Element zusammengefasst. 

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png)

Verbunden werden die Elemente eines Beines mit jeweils einer Klammer, die am Servohorn montiert und auf der anderen Seite von einem Gegenlager stabilisiert wird (ein Pin mit Kugellager). Zwei Maschinenschrauben halten die Klammer zusammen.

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png)

## Zusammenbau

Zunächst druckt man die [Servohalter](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_coxa_femur_v1.stl) für _Coxa_ und _Femur_, sowie die Teile für zwei Klammern ([oben](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_top_v1.stl), [unten](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_bottom_v1.stl)) und den [Fuß](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_tibia_tarsus_v1.stl) (_Tibia + Tarsus_). Dazu benötigt man zwei Servos und die Schrauben, die mit dem Servo geliefert werden, außerdem einige M2 Maschinenschrauben inkl. Muttern und zwei Kugellager. 

> [<img align="left" src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" alt="Drawing" width="40"/>](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png)
**HINWEIS: _Der Halter für den _Coxa_-Servo ist nun in den Rahmen des Roboters integriert; d.h. man benötigt den Servohalter nur einmal. Die Montage ist aber ansonsten sehr ähnlich, nur dass der _Coxa_-Servo im Rahmen des Roboterkörpers moniert wird._**  


Die genauen Bezeichnungen aller Teile sind [unten](https://github.com/teuler/hexbotling/wiki/Beine#material) aufgelistet und hier gezeigt:

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png)

Der Zusammenbau eines Beins wird im [Video](https://youtu.be/HZH1UBr0M4s) ab Minute 1:30 gezeigt; das fertige Bein sieht so aus:

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png)

Bei den beiden Servos muss das Servohorn einigermaßen mittig aufgesetzt werden, so wie im Video gezeigt. Die Kalibrierung folgt später per Software beim Testen.

## Test

Um das Bein rasch zu testen, wurde es an einen [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) angeschlossen. Auf diesem lief die aktuelle [Pimoroni-Version](https://github.com/pimoroni/pimoroni-pico/releases/tag/v1.18.6) der [MicroPython](https://micropython.org/)-Firmware (zu diesem Zeitpunkt v1.18). 

Das Skript [`calibrate_servos.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython/tests/calibrate_servos.py) erleichtern das Einstellen der Servos; auf welche Winkelbereiche und Mittelpunkte die Servos letztlich eingestellt werden hängt von der Aufhängung der Beine am noch zu entwerfenden Rumpf ab und wird in einem späteren Teil beschrieben. Für den ersten Test wurden die Servos zunächst so kalibriert, dass der _Femur_ gerade vom _Coxa_ weg zeigt und _Tibia/Tarsus_ rechtwinklig nach unten gerichtet ist.

Das Skript [`test_leg1.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython/tests/test_leg1.py) bewegt das Bein testweise.

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png)

## Werkzeuge

* [OpenSCAD](http://openscad.org/) für die Konstruktion der 3D-Objekte mittels Skriptsprache.
* [Thonny](https://thonny.org/) oder [Atom](https://github.com/atom/atom) mit dem [`pymakr`-Plugin](https://docs.pycom.io/pybytes/pymakr-online/) als Entwicklungsumgebung für [MicroPython](https://micropython.org/)* Die Prototypen der Teile wurden auf einem [DigiLab 3D45 3D-Drucker](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) von DREMEL gedruckt. Als Filament habe ich ECO-ABS (im Grunde eine Art von PLA) verwendet.

## Material

Bezeichnung | | Teil | mögliche Bezugsquelle
:---|:---|:---|:---
| | | 
Servo | 12x | HS-40 Micro-Servo | z.B. [Voelkner](https://www.voelkner.de/products/584589/Hitec-Micro-Servo-HS-40-Analog-Servo-Getriebe-Material-Kunststoff-Stecksystem-JR.html)
Kugellager | 12x | MR63ZZ Miniatur-Kugellager, 3 x 6 x 2.5 mm | z.B. [Amazon](https://www.amazon.de/gp/product/B078RFDJXP/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
Schrauben | 12x | M2 Maschinenschrauben mit Muttern, 16 mm lang |
Schrauben | 12x | M2 Maschinenschrauben mit Muttern, 12 mm lang |
Plastikteile |  | 1 kompletter Satz für 6 Beine (siehe [hier](https://github.com/teuler/hexbotling/wiki/Beine#zusammenbau)) |

---
Zur [Entwicklung des Körpers](https://github.com/teuler/hexbotling/wiki/K%C3%B6rper) ...