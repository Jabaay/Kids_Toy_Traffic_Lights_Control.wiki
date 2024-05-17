# Project Description
The Traffic Light Controller project aims to develop an embedded system simulating traffic light operations at an intersection. It demonstrates the implementation of defensive programming techniques to ensure reliable and accurate system functionality. This project's versatility extends to various applications, including integration with Lego components to create functional Lego cities.

# Main Objective
The main goal of the Traffic Light Controller project is to develop a robust and dependable traffic light system that accurately simulates the behavior of traffic lights at an intersection, prioritizing safety and efficiency.

# Additional Features
In addition to the core functionality of controlling traffic lights, the project will implement defensive programming techniques to enhance system reliability.
- Input validation: Ensuring that input from sensors or buttons is within expected ranges and formats to prevent errors.
- Error handling: Implementing mechanisms to detect and gracefully recover from errors or unexpected conditions.
- Redundancy: Incorporating redundant checks or fail-safes to mitigate the impact of failures in critical components.
- State management: Maintaining consistent and predictable states throughout the system to prevent unexpected behavior.

# Development Process
The development process for the Traffic Light Controller project will follow a structured approach, incorporating iterative design and testing cycles. The project will begin with an initial prototype focusing on basic functionality, followed by incremental enhancements to incorporate defensive programming techniques. Regular testing and validation will be conducted throughout the development process to ensure the reliability and effectiveness of the system.

# Code Breakdown

## Traffic_LED.ino
This code file defines the pin numbers used for the traffic lights and buttons.
- Initializes the LED pins as outputs and button pins as inputs with resistors.
- A loop that continuously checks if the red or green buttons are pressed.
- Simulates vehicle traffic once the red button is pressed, or pedestrian crossing if the green button is pressed.
- Simulates the sequence of traffic lights (green-yellow-red) with delays between each switch.

## Pedestrian_LCD.ino
- Initializes an LCD display and defines the pins for the LCD components.
- Activates the pedestrian crossing sequence by displaying a message on the LCD, turning on the appropriate LEDs, when the pedestrian button is pressed.
- Resets the system by displaying a waiting message on the LCD and turning off the LEDs after the pedestrian crossing sequence is completed.

# Unique Aspects 
The uniqueness of this project lies in its emphasis on defensive programming techniques to enhance system robustness and reliability. By prioritizing defensive programming principles, the Traffic Light Controller project aims to deliver a highly dependable embedded system capable of accurately simulating real-world traffic light operations.

# Conclusion
The Traffic Light Controller project represents a significant effort in developing an embedded system that not only achieves its primary goal of simulating traffic light operations but also incorporates defensive programming techniques to ensure system reliability and robustness. Through iterative design, testing, and implementation, the project aims to deliver a high-quality solution that demonstrates the effectiveness of defensive programming principles in embedded systems development.

