In this project, you can see a working example of a CO2 sensor (COZIR AH-5000) that additionally offers Temperature and Relative Humidity readings for indoor air quality monitoring. 

![image](https://user-images.githubusercontent.com/7010042/227527129-a0ea29c6-f413-4f7e-a075-4d0c9c3de07d.png)

_The components (Nokia-type LCD screen, ESP32 board, COZIR CO2/Temperature/R.Humidity sensor._


![image](https://user-images.githubusercontent.com/7010042/227527184-c27dea33-9082-45a9-b16c-d0d6b3aea69e.png)

_The LCD screen pinout._


![image](https://user-images.githubusercontent.com/7010042/227532358-0fd12c43-a6d9-46c7-83cd-75c0c5c2467d.png)

![image](https://user-images.githubusercontent.com/7010042/227533275-eafa885a-1b7b-4d1d-a112-b25abbf7be17.png)

![image](https://user-images.githubusercontent.com/7010042/227533385-5341538d-e2af-41b7-8caf-2e58d670ca40.png)

_The sensor pinout._

[COZIR Sensor Datasheet](https://docs.rs-online.com/f74a/A700000007095278.pdf).


**COZIR Sensor**
* GND -> GND sensor
* RX2 -> TX sensor
* TX2 -> RX sensor

**Common connection**
* 3V3 -> VCC (sensor) + VCC (screen)

**NOKIA Screen**
* GND -> GND Screen
* D15 -> CE
* D2 -> RST
* D4 -> DC
* D18 -> CLK
* D23 -> DIN

More info to be added soon...