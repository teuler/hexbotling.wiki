* [Design](https://github.com/teuler/hexbotling/wiki/Körper#Design)

## Design

Auf den folgenden Bildern ist der Rahmen dargestellt, der die Basis des Roboterkörpers bildet. Die _Coxa_-Elemente sind in den Rahmen integriert - anders als noch bei der Entwicklung der Beine vorgesehen. Mit den _Coxa_ am Rahmen wird der Roboter stabiler und eine Befestigung entfällt.

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/body_design.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/body_design.png)  

Die Servo-Batterien (siehe auch [Stromversorgung](https://github.com/teuler/hexbotling/wiki/Stromversorgung)) sind unten im Rahmen eingehängt. Hinten im Rahmen ist Loch für einen Schalter für die Servo-Stromversorgung vorgesehen; die beiden Löcher vorne sind für die Montage zukünftiger Erweiterungen, z.B. Sensoren. Hinten auf dem Rahmen befinden sich Pfosten, auf die ein [servo2040](https://shop.pimoroni.com/products/servo-2040?variant=39800591679571)-Board von Pimoroni montiert wird. Es steuert u.a. die Servos. 

Vorne oben auf dem Rahmen ist Platz für einen zweiten Akku, um die Boards unabhängig von der Servostromversorgung zu machen. Darüber kann ein zweites Board ("optional custom board") für zukünftige Erweiterungen angebracht werden.

## Werkzeuge

* [OpenSCAD](http://openscad.org/) für die Konstruktion der 3D-Objekte mittels Skriptsprache.
* [Thonny](https://thonny.org/) oder [Atom](https://github.com/atom/atom) mit dem [`pymakr`-Plugin](https://docs.pycom.io/pybytes/pymakr-online/) als Entwicklungsumgebung für [MicroPython](https://micropython.org/)
* Die Prototypen der Teile wurden auf einem [DigiLab 3D45 3D-Drucker](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) von DREMEL gedruckt. Als Filament habe ich ECO-ABS (im Grunde eine Art von PLA) verwendet.

## Material

Bezeichnung | | Teil | mögliche Bezugsquelle
:---|:---|:---|:---
| | | 
Servo | 12x | HS-40 Micro-Servo | z.B. [Voelkner](https://www.voelkner.de/products/584589/Hitec-Micro-Servo-HS-40-Analog-Servo-Getriebe-Material-Kunststoff-Stecksystem-JR.html)
Kugellager | 12x | MR63ZZ Miniatur-Kugellager, 3 x 6 x 2.5 mm | z.B. [Amazon](https://www.amazon.de/gp/product/B078RFDJXP/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
Schrauben | 12x | M2 Maschinenschrauben mit Muttern, 16 mm lang |
Schrauben | 12x | M2 Maschinenschrauben mit Muttern, 12 mm lang |
Plastikteile |  | 1 kompletter Satz für 6 Beine, siehe Bild oben |



