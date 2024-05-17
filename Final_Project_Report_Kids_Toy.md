# Project Description
The Traffic Light Controller project aims to develop an embedded system simulating traffic light operations at an intersection. It demonstrates the implementation of defensive programming techniques to ensure reliable and accurate system functionality. This project's versatility extends to various applications, including integration with Lego components to create functional Lego cities.

# Main Objective & Features
The main goal of the Traffic Light Controller project is to develop a robust and dependable traffic light system that accurately simulates the behavior of traffic lights at an intersection, prioritizing safety and efficiency.
- Controllable and customizable LED patterns and LCD messages with buttons

# Development Process
The development process for the Traffic Light Controller project will follow a structured approach, incorporating iterative design and testing cycles. The project will begin with an initial prototype focusing on basic functionality, followed by incremental enhancements to incorporate defensive programming techniques. Regular testing and validation will be conducted throughout the development process to ensure the reliability and effectiveness of the system.

## Basic Setup
The project uses a full-size breadboard, 3 LEDs (red, green, yellow), 3 resistors of 220 ohms, an Arduino Uno 3 microcontroller, and a 16x2 LCD screen.<br><br>
![Basic Setup](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Images/Setup.png)

## LCD & LCD Setup
Buttons are used to control the LED patterns. Without any button inputs, the LEDs will switch between each other by itself with a predefined delay. While the green button is pressed, the green LED will light up if it's not already lightened up, the same goes for the red button. Additionally, the yellow LED will be turned on if traffic lights are switched from green to red. <br>
Moreover, the LCD screen is used to display messages according to the LED patterns, which simulates the sidewalk signal: it prints "Cross" when the red traffic light is on, and prints "Do Not Cross" when the green traffic light is on.<br>

When the red LED is on, the LCD screen will print "Cross" as an indicator for the pedestrians to start crossing the sidewalk.<br><br>
![Red-LED-Cross.png](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Images/Red-LED-Cross.png)<br>

When the green LED is on, the LCD screen will print "Do Not Cross" as an indicator for the pedestrians to not crossing the sidewalk.<br><br>
![Green-LED-Dont-Cross.png](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Images/Green-LED-Dont-Cross.png)


## Complete Run

# Code Breakdown
NOTE: Only [FINAL_Traffic_Control.ino](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/FINAL_Traffic_Control.ino) is used for the implementation of this project, the other two only act as a placeholder, as documentations on how those files take care of the components. [Sidewalk_LCD.ino](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Sidewalk_LCD.ino) is mainly for controlling the LCD patterns, whereas [Traffic_LED.ino](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Traffic_LED.ino) is in charge of changing the texts on the LCD screen.

## Traffic_LED.ino
This code file defines the pin numbers used for the traffic lights and buttons.
- Initializes the LED pins as outputs and button pins as inputs with resistors.
- A loop that continuously checks if the red or green buttons are pressed.
- Simulates vehicle traffic once the red button is pressed, or pedestrian crossing if the green button is pressed.
- Simulates the sequence of traffic lights (green-yellow-red) with delays between each switch.

## Sidewalk_LCD.ino
- Initializes an LCD display and defines the pins for the LCD components.
- Activates the pedestrian crossing sequence by displaying a message on the LCD, turning on the appropriate LEDs, when the pedestrian button is pressed.
- Resets the system by displaying a waiting message on the LCD and turning off the LEDs after the pedestrian crossing sequence is completed.

# Unique Aspects 
The uniqueness of this project lies in its emphasis on defensive programming techniques to enhance system robustness and reliability. By prioritizing defensive programming principles, the Traffic Light Controller project aims to deliver a highly dependable embedded system capable of accurately simulating real-world traffic light operations.

# Conclusion
The Traffic Light Controller project represents a significant effort in developing an embedded system that not only achieves its primary goal of simulating traffic light operations but also incorporates defensive programming techniques to ensure system reliability and robustness. Through iterative design, testing, and implementation, the project aims to deliver a high-quality solution that demonstrates the effectiveness of defensive programming principles in embedded systems development.

