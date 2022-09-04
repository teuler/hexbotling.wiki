In the finished robot, the servo2040 board (_server_) is to take over the control of the servos and the processing of certain sensors. A second microcontroller (_client_) does the "thinking" and controls the robot by sending simple commands to the servo2040 board via a serial connection. 

To optimize the robot's movements and to develop the command protocol, I first focused on a test version where the serial commands are sent from a PC via a Bluetooth connection. A game controller is attached to the PC. The Python script [`hexbotling_remote_bluetooth.py`](https://github.com/teuler/hexbotling/blob/main/code/hexbotling_remote_bluetooth.py) translates joystick movements etc. into commands and sends them via Bluetooth directly to the servo2040 board.

* [Wiring](https://github.com/teuler/hexbotling/wiki/Testversion-(remote)#wiring)
* [MicroPython code](https://github.com/teuler/hexbotling/wiki/Testversion-(remote)#MicroPython code)
* [Remote control-with-gamecontroller](https://github.com/teuler/hexbotling/wiki/Testversion-(remote)#remote-control-with-gamecontroller)
* [Troubleshooting](https://github.com/teuler/hexbotling/wiki/Testversion-(remote-controlled)#troubleshooting)

## Wiring

[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png" alt="Drawing" width="500" align="right"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_2.png)

* __Powering the microcontroller__ - The `5V` pin is connected to one of the `(+)` pins of the servo rail. A Schottky diode ensures that no significant current flows from the USB termination towards the servo battery.

* __Bluetooth connection__ - A Bluetooth module (e.g. [HC-05](https://www.makershop.de/module/kommunikation-module/hc-05-bluetooth/)) is also powered via the servo bar and communicates with the microcontroller via GPIO pins `12` (-> `TXD`) and `13` (-> `RXD`). The UART port `0` of the rp2040 controller can be addressed via these pins. The counterpart of the module is connected to the PC via a USB UART interface (["FTDI adapter"](https://de.wikipedia.org/wiki/FTDI)).

* __LED__ - An LED is connected to `GPIO17` via a resistor. It is useful for debugging, e.g. to visualize when the robot got a new command and how long it took to process it. For this the LEDs of the servo2040 board are not well suited because of the overhead in driving them.

The wiring of the servo2040 board and the numbering of the servo motors of the robot are shown below (__Fig. 5.1__).

Fig. 5.1 - Wiring of the test version of the robot.  |
:--|
[<img src="https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png" alt="Drawing" width="880"/>](https://github.com/teuler/hexbotling/blob/main/pictures/setup_remote_version_1.png) |

## MicroPython code

The MicroPython code can be found in the folder [`code/hexbotling`](https://github.com/teuler/hexbotling/tree/main/code/hexbotling). When [`main.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/main.py) starts automatically, it puts the robot in a neutral position and waits for commands via `UART0`. Incoming commands are processed; the robot responds with a status message (`CMD_STA`).  

The current set of commands is described in [`hbxl_global.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/hxbl_global.py):
```
CMD_NONE = const(0)
# Nothing to do, no parameters
#
CMD_STOP = const(1)
# Stop the robot immediately, no parameters
#
CMD_MOVE = const(2)
# Move robot; direction and velocity depends on the parameters:
# `dir`: with `dir` < 0 a left and `dir` > 0 a right turn, and `dir` size
# giving the turning strength (0 <= |`dir`| <= 100)
# e.g. 100=turn in place, 20=walk in a shallow curve).
# `vel`: with 1 <= `vel` <= 125 and `vel` == 50 normal velocity
# `rev`: 1=reverse movement, 0=normal
# `lift`: leg lift in [°]
#
# CMD_STA = const(20)
# Acknowledge command and return status:
# `cmdID`: ID of last received command
# `sLoad`: Current servo load in [A*10]
# `sVolt`: Voltage of servo battery in [V*10]
#
# CMD_POWER_DOWN = const(99)
# Bring legs in resting position and power down
#
```

Central for the exchange of messages (commands and status messages) is the module [`messenger.py`](https://github.com/teuler/hexbotling/blob/main/code/micropython-server/robotling_lib/misc/messenger.py). It provides the class `Messenger` in a version for MicroPython (`MessengerUART`) and one for standard Python (`MessengerCOM`). The latter packages a list of numeric parameters into an ASCII encoded representation that can be sent robustly and quickly over a serial connection. 

## Remote control with game controller

Remote control is enabled by a Python script ([`hexbotling_remote_bluetooth.py`](https://github.com/teuler/hexbotling/blob/main/code/hexbotling_remote_bluetooth.py)) that runs on a PC. It is tested under Windows, but should also run under other operating systems. Besides the above mentioned bluetooth modules and the FTDI adapter you need a [pygame](https://www.pygame.org/wiki/GettingStarted)-compatible PS3 controller (e.g. [this](https://www.amazon.de/gp/product/B07J4G4L5T/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)). 

The following takes place in a shell (e.g. Powershell):

1. the Python script requires [`numpy`](https://numpy.org/) and [`pygame`](https://www.pygame.org/wiki/GettingStarted); you need to install these packages if you don't already have them.

   ```
   pip install numpy, pygame
   ```
2. change to the directory where the script is located. There must be also the folders `modules` and `hexbotling`, which must be accessed by the script. 

3. start the script with the following line, where `-p 7` is the number of the COM port the Bluetooth module is connected to via the FTDI adapter (see above).
   ```
   python .\hexbotling_remote_bluetooth.py -p 7
   ```

   If both a game controller and the COM port were found, and also contact with the robot could be established, you will see the following output in the shell:

   ```
   Remote control for Hexabotling via BT (v0.2.0.0)
   Opening COM port ... COM7 open w/ 115200 Bd.
   Pinging server ...
   Server responded.
   Checking for joystick ... Joystick found.
   Ready.
   ```

   In the REPL (i.e. on the robot page), you should see the following:

   ```
   >>> 
   MPY: soft reboot
   Hexbotling server (servo2040 board, software v0.1.0.0) w/ MicroPython 1.19.0 (rp2)
   Initializing ...
   [ GUID] robotling_e6609103c33b9e26         
   Initializing walk engine ...
   [INFO] LED array ready.                   
   [INFO] Analog sensors ready.              
   [INFO] Servo battery = 5.05 V             
   [INFO] Servo manager ready                
   [ INFO] Gait set to `tripod2`.              
   ... done.
   [INFO] Walk engine co-uses core 0.        
   [ INFO] 31% of 188kB RAM used (112496 bytes freed).
   [INFO] UART0 open w/ 115200 Bd.           
   [ INFO] Wait for ping from server ...      
   [ INFO ] Client responded.                  
   Ready.
   Entering loop ...
   ```

   Now you can control the robot with the gamecontroller. An overview of the commands is shown by the button "A".

## Troubleshooting

- Eine sehr nützliche Anleitung zum Paaren und Einstellen von Bluetoothmodulen wie HC-05 findet man [hier](https://wolles-elektronikkiste.de/hc-05-und-hc-06-bluetooth-module). Es kann etwas dauern, bis sich die Bluetooth-Module gefunden haben, also etwas warten und nicht gleich die Konfiguration verändern wollen.
- Wenn `hexbotling_remote_bluetooth.py` den COM-Port nicht findet, muss man schauen, ob nicht ein anderes Programm diesen blockiert (z.B. das `pymakr`-PlugIn in Atom).

---
<p align="center">
<a href="https://github.com/teuler/hexbotling/wiki/Stromversorgung">&lt;&lt; Stromversorgung</a></p>
