Here is the [video](https://youtu.be/HZH1UBr0M4s) about this section.

* [Design](https://github.com/teuler/hexbotling/wiki/Legs#design)
* [Assemby](https://github.com/teuler/hexbotling/wiki/Legs#assembly)
* [Testing](https://github.com/teuler/hexbotling/wiki/Legs#testing)
* [Tools](https://github.com/teuler/hexbotling/wiki/Legs#tools)
* [Material](https://github.com/teuler/hexbotling/wiki/Legs#material)

## Design

First, a model of a micro-servo was created using [OpenSCAD](http://openscad.org/). This will be used later to "hollow out" the 3D parts that hold servos. I.e. if you adjust the servo dimensions, these 3D parts will change automatically.

The names of the leg elements are roughly based on the [insect leg](https://de.wikipedia.org/wiki/Insektenbein); however, due to the lack of degrees of freedom in this robot leg, the comparison is somewhat inacurate. _Coxa_ (the base of the leg or "hip") and _Femur_ ("thigh") consist of the same parts, only rotated 90° around the leg axis; these parts contain the two servos of the leg. _Tibia_ ("splint leg") and _Tarsus_ ("foot") are combined into one element. 

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_design.png)

The elements of one leg are connected with one clamp each, which is mounted on the servo horn and stabilized by a counter bearing on the other side (a pin with ball bearing). Two machine screws hold the clamp together.

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/scad_5.png)

## Assembly

First, print the [servo holder](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_coxa_femur_v1.stl) for _coxa_ and _femur_, as well as the parts for two braces ([top](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_top_v1.stl), [bottom](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_bottom_v1.stl)) and the [foot](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_tibia_tarsus_v1.stl) (_tibia + tarsus_). This requires two servos and the screws that come with the servos, plus some M2 machine screws including nuts and two ball bearings. 

> [<img align="left" src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" alt="Drawing" width="40"/>](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png)
**NOTE: _The holder for the _Coxa_ servo is now integrated into the frame of the robot; that is, you only need the servo holder once. However, the assembly is otherwise very similar, except that the _Coxa_ servo is mounted in the frame of the robot body._**  

The exact designations of all parts are listed [below](https://github.com/teuler/hexbotling/wiki/Beine#material) and shown here:

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_1_wLabels.png)

The assembly of a leg is shown in the [video](https://youtu.be/HZH1UBr0M4s) starting at minute 1:30; the finished leg looks like this:

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_2_wLabels.png)

For both servos, the servo horn must be positioned reasonably centrally, as shown in the video. The calibration follows later via software during testing.

## Testing

To quickly test the leg, it was connected to a [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/). This was running the latest [Pimoroni version](https://github.com/pimoroni/pimoroni-pico/releases/tag/v1.18.6) of the [MicroPython](https://micropython.org/) firmware (currently v1.18). 

The script [`calibrate_servos.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython/tests/calibrate_servos.py) facilitate the setting of the servos; to which angles and center points the servos will eventually be set depends on how the legs will be mounted on the robot's body, which is yet to be designed, and will be described in a later part. For testing, the servos were initially calibrated so that the _femur_ points straight away from the _coxa_ and _tibia/tarsus_ is pointed down at a right angle.

The script [`test_leg1.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython/tests/test_leg1.py) moves the leg testwise.

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png" alt="Drawing" width="800"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png)

## Tools

* [OpenSCAD](http://openscad.org/) for the construction of the 3D objects using scripting language.
* [Thonny](https://thonny.org/) or [Atom](https://github.com/atom/atom) with the [`pymakr`-Plugin](https://docs.pycom.io/pybytes/pymakr-online/) as a development environment for [MicroPython](https://micropython.org/).
* The prototypes of the parts were printed on a [DigiLab 3D45 3D printer](https://www.dremel.com/de/de/p/dremel-digilab-3d45-3d-drucker-3d45-01-v724) from DREMEL. The filament I used was ECO-ABS (basically a type of PLA).

## Material

Name | | Part | Possible distributor
:---|:---|:---|:---
| | | 
Servo | 12x | HS-40 Micro-Servo | z.B. [Voelkner](https://www.voelkner.de/products/584589/Hitec-Micro-Servo-HS-40-Analog-Servo-Getriebe-Material-Kunststoff-Stecksystem-JR.html)
ball bearing | 12x | MR63ZZ miniature ball bearing, 3 x 6 x 2.5 mm | e.g. [Amazon](https://www.amazon.de/gp/product/B078RFDJXP/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)
Screws | 12x | M2 machine screws with nuts, 16 mm long |
Screws | 12x | M2 machine screws with nuts, 12 mm long |
Plastic parts | | 1 complete set for 6 legs, see picture above |

