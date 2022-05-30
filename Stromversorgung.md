Hier ist das [Video](https://youtu.be/HZH1UBr0M4s) zu diesem Abschnitt.

* [Design](https://github.com/teuler/hexbotling/wiki/Beine#design)
* [Zusammenbau](https://github.com/teuler/hexbotling/wiki/Beine#zusammenbau)
* [Werkzeuge](https://github.com/teuler/hexbotling/wiki/Beine#werkzeuge)
* [Material](https://github.com/teuler/hexbotling/wiki/Beine#material)

## Design

Zuerst wurde ein Modell eines Micro-Servos mit [OpenSCAD](http://openscad.org/) erstellt. Dieses wird später benutzt, um die 3D-Teile "auszuhöhlen", die Servos aufnehmen. D.h. wenn man die Servomaße anpasst, ändern sich diese 3D-Teile automatisch.

Die Bezeichnung der Beinelemente orientieren sich grob am [Insektenbein](https://de.wikipedia.org/wiki/Insektenbein); mangels Freiheitsgrade bei diesem Roboterbein hinkt der Vergleich allerdings. _Coxa_ (der Beinansatz bzw. "Hüfte") und _Femur_ ("Oberschenkel") bestehen aus denselben Teilen, nur um 90° um die Beinachse verdreht; diese Teile enthalten die beiden Servos des Beins. _Tibia_ ("Schienenbein") und _Tarsus_ ("Fuß") sind in einem Element zusammengefasst. 

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png)