|SL NO|SENSORS|
|--|--|
|1.| ESP32 to Relay: The ESP32 will send digital signals to control the relay or for switching the heating element and fan on/off.|
|2. |DHT22 Sensor to ESP32: The DHT22 sensor will be connected to one of the digital input pins of the ESP32 to monitor the temperature and humidity.|
|3. |Relay Control for Heating: The ESP32 can turn the relay on or off, controlling the heating element's power supply.|
|4. |Fan Control: A similar setup to the heating element, with the relay or MOSFET controlled by the ESP32.|

|
![image](https://github.com/user-attachments/assets/f7588260-9511-4bef-8c31-8987dc13ce52)|
|--|

|ESP32: The ESP32 microcontroller controlling and coordinating all other components.

DHT11 Sensor: This sensor is used to measure the temperature and humidity of the dehydrator's environment.

Buzzer: A buzzer can be used to provide auditory alerts, such as when the drying cycle is complete or if there's an error.

Relay Module: The relay module is used to control high-power components like motors (fans and heating elements).

2 Motors: Two motors are used: one for the fan (air circulation) and one for the 
OLED Screen: An OLED screen displays real-time information such as temperature, humidity, drying time, and status.|
