## Hexbotling

"Hexbotling" ist ein Roboterprojekt in Arbeit. Das Ziel ist ein relativ kleiner und einfacher, 3D-gedruckter Laufroboter mit 6 Beinen und je 2 Freiheitsgraden (2DOF). Anstatt gleich ein fertiges Projekt zu dokumentieren, zeige ich hier die Entwicklung. Dies bedeutet auch, dass sich frühere Designentscheidungen später ändern können; wo dies der Fall ist (bzw. war), gebe ich einen entsprechenden Hinweis.

## Inhaltsverzeichnis

1. Werkzeuge und Material ([DE](https://github.com/teuler/hexbotling/wiki/Werkzeuge-und-Material)|[EN](https://github.com/teuler/hexbotling/wiki/Tools-and-Material))  
2. Entwicklung der Beine ([DE](https://github.com/teuler/hexbotling/wiki/Beine)|[EN](https://github.com/teuler/hexbotling/wiki/Legs))  
3. Entwicklung des Körpers ([DE](https://github.com/teuler/hexbotling/wiki/K%C3%B6rper)|EN)  
4. Stromversorgung ([DE](https://github.com/teuler/hexbotling/wiki/Stromversorgung)|EN)  
5. Testversion (ferngesteuert) ([DE](https://github.com/teuler/hexbotling/wiki/Testversion-(ferngesteuert))|[EN](https://github.com/teuler/hexbotling/wiki/Test-version-(remote-controlled)))  

## History

Siehe [ReadMe](https://github.com/teuler/hexbotling/blob/main/README.md).

## Struktur der Repository

```
├───boards                         PCB ...
├───code     
|    ├───modules                   Hilfsmodule für Testskripte (PC)                      
|    └───hexbotling                MicroPython-Code
|        ├───robotling_lib         Funktionsbibliotheken
|        └───tests                 Testskripte
├───pictures                       Bilder für Wiki
└───printed_parts                  Druckbare Teile (.stl)
     └───openscad_files            Code für Teile (.scad) 
```