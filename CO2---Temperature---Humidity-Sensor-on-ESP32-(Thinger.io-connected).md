## Intro - Components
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


![image](https://user-images.githubusercontent.com/7010042/227552722-7434e0a1-e29f-4cc6-b94c-d602c9d2d602.png)

_The components are assembled on a prototyping board._

![image](https://user-images.githubusercontent.com/7010042/227553813-9e55e9fd-edff-470e-a615-95dd0502f0cd.png)

_The device going live!!!_


## Connections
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


## Air Quality Logic

In this code, you will notice some logic correlating CO2 levels with Air Quality. We consider the concentration between 300 - 1099PPM as healthy air, 1100 - 1999PPM as needing aeration, and 2000 - 4999PPM as dangerous air. You can see more information related to this logic [here.](https://ncceh.ca/documents/field-inquiry/carbon-dioxide-indoor-air#:~:text=The%20average%20outdoor%20air%20concentration,especially%20in%20poorly%20ventilated%20rooms.)

## ThingerIO Panel
The sensor is connected to [Thinger.io](https://thinger.io/) platform over wifi. A number of widgets are created including two text widgets (Temperature and Relative Humidity) showing the latest reading, a gauge widget showing the latest reading of CO2 concentration, and two charts showing the trends of temperature, relative humidity, and CO2 for the last 7 days, and, in 15-minute intervals. You will also notice a slider button that when activated sends a Fresh Air Calibration command to the sensor remotely via Thinger.io. This is a particularly useful feature as the sensor may need to be moved to an outdoor space and get calibrated in fresh air (i.e. in 400PPM). 

![image](https://user-images.githubusercontent.com/7010042/227538543-7817048f-4528-4c2d-a9fe-e51030558e8e.png)

_A view of the Thinger.io widgets and the charts._

It is always useful to include the `#define _DEBUG_` tag at the top of your *.ino file. It helps a lot to identify all sorts of issues or failures, for example, communication errors while your device is attempting to communicate with Thinger.io. In my case it was needed to add the tag: `#define _DISABLE_TLS_` to overcome the connection failures

See the Thinger.io documentation related to ESP32 board [here.](https://docs.thinger.io/arduino/espressif-esp32)

## BOM

The materials used in this project are the following:
1. [ESP32 Board](https://www.ebay.com/itm/325427583386?hash=item4bc4fed99a:g:lxAAAOSwezRg0~cD&amdata=enc%3AAQAHAAAAwJepfSIPBme3Kzka3a8tJ7%2FHi5Lx9KomovQTaywlncyH5UcEya0jDCvxZGFx1ugYd4%2F7TRRuDPo46nAd3ClqJDQeYKMFggj3bdP5uJwi431EmEIAE3auxh4jDbKxd6pbPL5h0UklzwLIngDI8EFuXeR84KAOXZorR9sRuFfJnUFkQVWMxSP5Ec1mSuLYQDpipT23ml2B5Odbr55xyyQHKL0tN8RE1DFo%2Bie3nhBKMHXgZ%2F1iD0UfxwG7UKq8i5wVKg%3D%3D%7Ctkp%3ABk9SR7q_vL7iYQ)

2. [NOKIA-type LCD Screen](https://www.ebay.com/itm/294549941530?hash=item44948b6d1a:g:jtsAAOSwnrRi~d8T&amdata=enc%3AAQAHAAAA8PG%2BlTYTH%2FytmFUb4P%2FcJuWDYcwFpYmLrAoZvDbT37MnC5Rvl1UBB7XVF9UBUnJZQdVwSLYH%2FcCDsicA2PGJqYvMZM0cmnWtgsfLNG04IPUdrNI3nNeuP9tOHUM39JEdOu09kh43NoTup3QpRglUdZGvz41g4wgNjIfFSEPygHHTGa3DaJ4i%2FQxdoDuD5YO4fzlGleCqX5qPkphFFOx2vQmDgsOfbOB137BCPXGdLMF1SSF8sWhhGDb70YumOjXbacvuOB49YanzApaJfwGTz1FXtGDAKYG%2FBanUp%2FaoRttUcuipkwrqXs9I3P1TmhZSMQ%3D%3D%7Ctkp%3ABFBMmMXHvuJh)

3. [COZIR AH-1 Sensor](https://www.digikey.com/en/products/detail/gas-sensing-solutions-ltd/COZIR-AH-1/9952878)


