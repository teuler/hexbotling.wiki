Here is the [video](https://youtu.be/HZH1UBr0M4s) about this section.

* [Design](https://github.com/teuler/hexbotling/wiki/Legs#design)
* [Assemby](https://github.com/teuler/hexbotling/wiki/Legs#assembly)
* [First test](https://github.com/teuler/hexbotling/wiki/Legs#testing)
* [Redesign](https://github.com/teuler/hexbotling/wiki/Legs#redesign)

## Design

First, a model of a micro-servo was created using [OpenSCAD](http://openscad.org/) (__Fig. 2.1__). This will be used later to "hollow out" the 3D parts that hold servos. I.e. if you adjust the servo dimensions, these 3D parts will change automatically.

The names of the leg elements are roughly based on the [insect leg](https://de.wikipedia.org/wiki/Insektenbein); however, due to the lack of degrees of freedom in this robot leg, the comparison is somewhat inacurate. _Coxa_ (the base of the leg or "hip") and _Femur_ ("thigh") consist of the same parts, only rotated 90° around the leg axis; these parts contain the two servos of the leg. _Tibia_ ("splint leg") and _Tarsus_ ("foot") are combined into one element. 

The elements of one leg are connected with one clamp each, which is mounted on the servo horn and stabilized by a counter bearing on the other side (a pin with ball bearing). Two machine screws hold the clamp together.

Fig. 2.1 - Design of the leg in OpenSCAD   |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_design_2.png" align="centre" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_design_2.png) |

> [<img src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" align="left" alt="Drawing" width="32" />](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png) Note: The foot was redesigned after the first tests (see [Redesign](https://github.com/teuler/hexbotling/wiki/legs#Redesign)).

<br> 

## Assembly

First, print the [servo holder](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_coxa_femur_v1.stl) for _coxa_ and _femur_, as well as the parts for two braces ([top](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_top_v1.stl), [bottom](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_link_bottom_v1.stl)) and the [foot](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_tibia_tarsus_v1.stl) (_tibia + tarsus_). This requires two servos and the screws that come with the servos, plus some M2 machine screws including nuts and two ball bearings (__Fig. 2.2__). 

The exact designations of all parts are listed [here](https://github.com/teuler/hexbotling/wiki/Tools-and-Material).

The assembly of a leg is shown in the [video](https://youtu.be/HZH1UBr0M4s) starting at minute 1:30. For both servos, the servo horn must be positioned reasonably centrally, as shown in the video. The calibration follows later via software during testing.

Fig. 2.2 - Assembly | 
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_3_wLabels.png" align="center" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_3_wLabels.png) | 
***

> [<img align="left" src="https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png" alt="Drawing" width="32"/>](https://github.com/teuler/hexbotling/blob/main/pictures/warnung.png) Note: The holder for the _Coxa_ servo is now integrated into the frame; you only need the servo holder once. However, the assembly is otherwise very similar.

<br>
  
## First test

To quickly test the leg, it was connected to a [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/). This was running the latest [Pimoroni version](https://github.com/pimoroni/pimoroni-pico/releases/tag/v1.18.6) of the [MicroPython](https://micropython.org/) firmware (currently v1.18). 

The script [`calibrate_servos.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/tests/calibrate_servos.py) facilitate the setting of the servos; to which angles and center points the servos will eventually be set depends on how the legs will be mounted on the robot's body, which is yet to be designed, and will be described in a later part. For testing, the servos were initially calibrated so that the _femur_ points straight away from the _coxa_ and _tibia/tarsus_ is pointed down at a right angle.

The script [`test_leg1.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/tests/test_leg1.py) moves the leg test-wise, as can be seen in the [video](https://youtu.be/HZH1UBr0M4s) starting at minute 6:15.

Fig. 2.3 - Test |  
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png" align="centre" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_3.png) | 

<br>

## Redesign  

During the first running tests with the servo batteries mounted, it became apparent that the legs could not straighten completely because the force of the outer servos was not sufficient. To shorten the lever arm, the foot (= _tibia_ and _tarsus_) was changed so that it is below the _femur_ (__Fig. 2.4__). This means that the legs no longer protrude as far to the sides and the robot becomes somewhat more compact. The new version of the foot can easily be exchanged for the old one; nothing has changed at the connection point.

In addition, the new [foot](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_tibia_tarsus_v2.stl) has been modified so that one side is completely flat and the part can now be arranged horizontally on the printing platform, making it easier to print. Since the flat side is now missing a block on which one side of the clamp sits, you need a small [adapter](https://github.com/teuler/hexbotling/blob/main/printed_parts/leg_tibia_tarsus_v2_adapter_v1.stl) that simply "clicks" onto the flat side of the foot.

Fig. 2.4 - Comparison of leg designs  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/leg_comparison.png" align="center" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/leg_comparison.png) |

---
<p align="center"><a href="https://github.com/teuler/hexbotling/wiki/Tools-and-Material">&lt;&lt; Tools & Materials</a> | <a href="https://github.com/teuler/hexbotling/wiki/body">Development of the body &gt;&gt;</a></p>