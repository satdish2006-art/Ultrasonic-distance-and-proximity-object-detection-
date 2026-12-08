# Ultrasonic-distance-and-proximity-object-detection-
Aim 
To measure distance using an HC-SR04 and use a threshold for object detection. 
Learning Objectives 
•	Generate a trigger pulse. 
•	Measure echo time. 
•	Convert time to distance. 
•	Use distance threshold for automation. 
Required Components / Software 
•	Arduino Uno or ESP32 
•	HC-SR04 
•	LED/buzzer 
•	Optional servo barrier 
Theory 
An ultrasonic sensor measures the time taken for a pulse to travel to an object and return. Distance is estimated from time-of-flight and the speed of sound. In an ESP32 system, the HC-SR04 ECHO output must be reduced to a safe logic level when the module outputs 5 V. 
 
 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
TRIG 	Arduino D9 / ESP32 GPIO 5 	Output from MCU 
ECHO 	Arduino D10 / ESP32 GPIO 18 through level shifting/divider if needed 	Input to MCU 
VCC 	Sensor VCC according to module specification 	Power 
GND 	Sensor GND -> MCU GND 	Common reference 
Alarm 	D8 / GPIO 2 -> LED resistor -> LED -> 
GND 	Object-present indication 
Procedure 
1)	Connect the sensor. 
2)	Generate a 10 microsecond trigger pulse. 
3)	Use pulse In() to measure ECHO. 
4)	Calculate distance. 
5)	Set an object threshold such as 20 cm. 
6)	Move an object toward and away from the sensor and record the response.
Program / Logic





Result 
Distance is measured and the object threshold is used to generate an output signal. 
