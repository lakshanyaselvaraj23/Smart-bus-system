🚌 Bus Passenger Monitoring System

📌 Project Description

The Bus Passenger Monitoring System is an Arduino-based project designed to count passengers entering a bus using an IR sensor. It displays the passenger count on a 16x2 I2C LCD display and alerts when the passenger count exceeds the maximum permitted limit.

🎯 Objectives

- Automatically count passengers entering the bus.
- Display the real-time passenger count.
- Monitor bus occupancy.
- Identify overcrowding conditions.

🛠️ Components Required

- Arduino Uno
- IR Sensor
- 16x2 I2C LCD Display
- Jumper Wires
- Breadboard
- USB Cable

💻 Software Requirements

- Arduino IDE
- LiquidCrystal_I2C Library
- Wire Library

⚙️ Working Principle

1. The IR sensor detects a passenger entering the bus.
2. The Arduino reads the sensor signal.
3. The passenger count increases whenever a new entry is detected.
4. The LCD displays the total passenger count.
5. If the passenger count exceeds 40, the LCD displays "Overcrowded!".
6. Otherwise, it displays "Bus Normal".

🔌 Pin Connections

Component| Arduino Pin
IR Sensor OUT| Digital Pin 2
LCD SDA| A4
LCD SCL| A5
LCD VCC| 5V
LCD GND| GND

🚀 Features

- Automatic passenger counting.
- Real-time LCD display.
- Overcrowding detection.
- Simple and cost-effective design.

📋 Maximum Passenger Limit

40 Passengers

- Passenger count ≤ 40: Bus Normal
- Passenger count > 40: Overcrowded!

📂 Code

The Arduino source code is available in this repository.

🔮 Future Improvements

- Add a buzzer alert for overcrowding.
- Implement entry and exit counting.
- Add IoT-based monitoring.
- Display bus occupancy remotely.

👩‍💻 Conclusion

This project provides a simple and efficient solution for monitoring bus passenger occupancy. It helps identify overcrowding and supports safer public transportation.