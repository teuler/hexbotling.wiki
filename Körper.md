* [Design](https://github.com/teuler/hexbotling/wiki/Körper#Design)

## Design

Auf den folgenden Bildern (__Abb. 1__) ist der Rahmen dargestellt, der die Basis des Roboterkörpers bildet. Die _Coxa_-Elemente sind in den Rahmen integriert - anders als noch bei der Entwicklung der Beine vorgesehen. Mit den _Coxa_ am Rahmen wird der Roboter stabiler und eine Befestigung entfällt.

Die Servo-Batterien (siehe auch [Stromversorgung](https://github.com/teuler/hexbotling/wiki/Stromversorgung)) sind unten im Rahmen eingehängt. Hinten im Rahmen ist Loch für einen Schalter für die Servo-Stromversorgung vorgesehen; die beiden Löcher vorne sind für die Montage zukünftiger Erweiterungen, z.B. Sensoren. Hinten auf dem Rahmen befinden sich Pfosten, auf die ein [servo2040](https://shop.pimoroni.com/products/servo-2040?variant=39800591679571)-Board von Pimoroni montiert wird. Es steuert u.a. die Servos. 

Vorne oben auf dem Rahmen ist Platz für einen zweiten Akku, um die Boards unabhängig von der Servostromversorgung zu machen. Darüber kann ein zweites Board ("optional custom board") für zukünftige Erweiterungen angebracht werden.

Abb. 1 - Entwurf des Körper-Rahmens in OpenSCAD   |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/body_design.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/body_design.png) |

Um den eher sperrigen Spannungswandler für die Servos zu montieren, habe ich einen Halter entworfen (rot in __Abb. 2__), der unten hinten angebracht wird.

Abb. 2 - Rahmen von unten mit Halter für Spannungswandler (in OpenSCAD) |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/voltage_converter_holder_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/voltage_converter_holder_1.png) |

Die folgenden Bilder (__Abb. 3__) zeigen den Roboter mit dem ersten Design der Beine (links, gelbe "Füße") und nach der Überarbeitung (rechts, grüne "Füße"); in beiden Fällen ohne Platinen und Akkus. 

Zu den Gründen der Überarbeitung, siehe [hier](https://github.com/teuler/hexbotling/wiki/Beine#redesign).

Abb. 3 - Vergleich des Bein-Designs (in OpenSCAD) |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/complete_different_legs.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/complete_different_legs.png) |


---
<p align="center"><a href="https://github.com/teuler/hexbotling/wiki/Beine">&lt;&lt; Entwicklung der Beine</a> | <a href="https://github.com/teuler/hexbotling/wiki/Stromversorgung-(Servos)">Stromversorgung der Servos &gt;&gt;</a></p>

