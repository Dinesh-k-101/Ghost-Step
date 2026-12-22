# Ghost-Step
Smart injured leg pressure monitoring system for patient overloading while using crutches
Smart Leg Pressure Monitoring Shoe
README | ESP32 Arduino prototype
Overview
This prototype reads two force-sensitive resistors (FSRs) and gives visual, vibration and buzzer alerts when either reading exceeds a configurable threshold. It is a demonstration, not a medical device.
Components
ESP32, two FSRs, two LEDs, active buzzer, vibration motor, resistors, motor driver and suitable power supply.
Pin assignments
Component	GPIO
Heel FSR	34
Middle FSR	35
Green LED	25
Red LED	26
Motor driver	27
Active buzzer	33
Setup and use
1.	Connect each FSR using a voltage divider to its analog input. Keep ESP32 input voltage within 3.3 V.
2.	Use current-limiting resistors for LEDs. Drive the motor through a suitable transistor or motor driver with a flyback diode; do not power it directly from a GPIO. Check buzzer current and voltage compatibility.
3.	Open the supplied sketch in Arduino IDE, select the correct ESP32 board and port, and upload.
4.	Open Serial Monitor at 115200 baud. Read the heel and middle values and adjust threshold (initially 1500) for bench testing.
5.	If either reading exceeds the threshold, the red LED, motor and buzzer turn on. Otherwise the green LED turns on. Readings update every 200 ms.
Limitations and safety
Raw ADC values are not calibrated force or pressure measurements. Sensor placement and response vary. Do not use this prototype to determine safe weight bearing or make treatment decisions; consult a clinician for rehabilitation guidance. Test electronics on a bench before wearing.
