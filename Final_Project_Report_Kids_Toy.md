# Project Description
The Traffic Light Controller project aims to develop an embedded system simulating traffic light and sidewalk signal operations at an intersection, which can be versatility extended into various applications, including integration with Lego components to create functional Lego cities for kids.

# Main Objective & Features
The main goal of the Traffic Light Controller project is to develop a robust and dependable traffic light system that simulates the behavior of traffic lights and sidewalk signals at an intersection.
- Controllable and customizable system
- Togglable LED lights
- Functional pressbuttons that can change LED patterns
- LCD screen that displays message accordingly

# Hardware Components
The following is the list of the hardware components used for this project and purchase links.
- [Arduino Uno R3](https://www.amazon.com/ELEGOO-Board-ATmega328P-ATMEGA16U2-Compliant/dp/B01EWOE0UU/ref=sr_1_4?dib=eyJ2IjoiMSJ9.l-LnYHdK3nC_IV8JzW5avDFAqLRDaMJSkroaZhdQMdjx6XuRdjtv5wHn7eO4bdBoT86WeWuUXJjDwuXmzHiD0LBTsw0uJpgcAkvekc22LmaPK8ek-1L22Zec8KEwziByKqJ4S__MwLDYYGTuetJYOPcI0pREXdzjwAPszaaFlWFTv_ORxoppYiGIaEGim-9dl1ijbqjQkJKS4deFU9rV66NQOTo4lGjXII813XOOWdM.ImPeAoTI56viAWqpMduCVYQO18i46wdP0qEfAufVkZg&dib_tag=se&keywords=arduino+uno&qid=1715984305&sr=8-4) (x1)
- [LCD Screen](https://www.amazon.com/GeeekPi-Character-Backlight-Raspberry-Electrical/dp/B07S7PJYM6/ref=sr_1_4?crid=2I6YOLO9GAA9B&dib=eyJ2IjoiMSJ9.QYeVwCp156qlqD4Ok4gFqUssDPUCNd-lC6PcmawMNwqOStpPZfbzZgqSuw7Tbkcozj9qq73MOO4c5vDAZGYyhhGxwbHhJYOsBd33IoQXGt3jXXLgA5EjCxe2MUvSe0juzMTDfDyIzJiOPKtms4Pwe6YtixdvDkTVU6p4JPJhCrLWJKEJrso1hbNfZpd23bRRTahBDMkm53-k3ANLQM3rqf7brKMPHjkM6iP-50nj0fw.6-bfu-29VCBsAs3DWzLkK35HiezmJa2CbJmQ6__u568&dib_tag=se&keywords=lcd+screen&qid=1715984369&sprefix=lcd+screen%2Caps%2C104&sr=8-4) (x1)
- [Full-size Breadboard](https://www.amazon.com/EL-CP-003-Breadboard-Solderless-Distribution-Connecting/dp/B01EV6LJ7G/ref=sr_1_5?crid=3FW6C3KXNCW93&dib=eyJ2IjoiMSJ9.pZcr8q-UKCNtfsQDJ7PSOsFKAs0dzrQJFwnmHQrTI3PNxbVLLS3gIXZnpyrUuJyJxiyM9zuhR4IxMqIZ958K6eR5fH1-r-5-Q2f62ZiWHZz8mkZT27zlzVrO9uzGhQ1HsNi9sHO-AQOUuTqz55xxVWk4uxPQxFzLKG4yTCVPPfUT5P_8fgjS3DZklDKyze7rmsuggj4EXC2RHsn5Z4tY5BMpADojY0RE3ZAZQgmkuU8.gA3bKIAXywabwrB5BQdbEcGuhcE2BdwFMgdxQ67hp20&dib_tag=se&keywords=breadboard&qid=1715984386&sprefix=breadboard%2Caps%2C119&sr=8-5)
- [Starter Kit](https://www.amazon.com/Smraza-Breadboard-Resistors-Mega2560-Raspberry/dp/B01HRR7EBG/ref=sr_1_5_pp?crid=1HQPGOCSBQ83X&dib=eyJ2IjoiMSJ9.KEwcBQTALayd_Eq_zNF4ohD0UEnO0x-HD3Y5Sp9o7QvZAAgVoEYgKKIJA_iriW7fBRF_K_06fj7e-Np1lr9OwFwVjU2HpI8Qsp1eymVMYgU17SQ7l3NcRijumuY0xtHwH35low0kkA7uOZfxpFG20qbRaBhKPqZldjvb3CDJ_2GyhR7bWQQyfXxnCSURTmXEmD7FOJ1HITUMTNabyc4-j3UQGTAd7enHfq4ESiYT5oU3KaE_vww911iK-5kEzBJK7r5c_-rJQI4EeJSXX5BReOc5T2niyuFkQdOsl1v6uVY.I_qt2EDyj-eT6yxIebWhWYlgWb1YhGqeVPWSeonQxgU&dib_tag=se&keywords=starter+kit&qid=1715984400&sprefix=starter+kit%2Caps%2C104&sr=8-5) that includes the following:<br>
  - LED lights (x3)
  - 220 Ω Resistors (x2)
  - 6mm Pushbuttons (x2)

# Development Process
The development process for the Traffic Light Controller project will follow a structured approach, incorporating iterative design and testing cycles.

## Testing & Debugging
- **LED Pattern** wa implemented first, including switching between different LEDs and configuring the delays between each of them.
- **Press Button** functionality was implemented second, as soon as the LEDs were finely tweaked. 
- **LCD Display** was implemented last after both the LEDs and press buttons worked harmoniously with each other. 

## Basic Setup
The following simulation is done with [Wokwi](https://wokwi.com/), a powerful online simulation tool.<br><br>
![Basic Setup](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Images/Setup.png)

## LCD & LCD Setup
Buttons are used to control the LED patterns. Without any button inputs, the LEDs will switch between each other by itself with a predefined delay. While the green button is pressed, the green LED will light up if it's not already lightened up, the same goes for the red button. Additionally, the yellow LED will be turned on if traffic lights are switched from green to red. <br>
Moreover, the LCD screen is used to display messages according to the LED patterns, which simulates the sidewalk signal: it prints "Cross" when the red traffic light is on, and prints "Do Not Cross" when the green traffic light is on.<br>

When the red LED is on, the LCD screen will print "Cross" as an indicator for the pedestrians to start crossing the sidewalk.<br><br>
![Red-LED-Cross.png](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Images/Red-LED-Cross.png)<br>

When the green LED is on, the LCD screen will print "Do Not Cross" as an indicator for the pedestrians to not cross the sidewalk.<br><br>
![Green-LED-Dont-Cross.png](https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/blob/main/Images/Green-LED-Dont-Cross.png)<br>

The LED lights will switch between different colors automatically (red-green, green-yellow-red) if no button input is detected (each light has a delay of 10 seconds).<br>

https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/assets/119708810/cc14c8ac-4550-47e9-b0c7-2c8e9c91ad22


## Button Setup
Press buttons are used to control the LED lights, which essentially mimics how crosswalk buttons work.<br>

If the green LED is on, and the red button is pressed, then it will switch to the red LED.<br>

https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/assets/119708810/bf5afbad-5023-4bb3-999f-697388d563a1



If the red LED is on, and the green button is pressed, then it will switch to the green LED.<br>

https://github.com/Jabaay/Kids_Toy_Traffic_Lights_Control/assets/119708810/3851f462-30a0-4b34-9607-2210b416a6b2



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
The uniqueness of this project lies in its emphasis on defensive programming techniques to enhance system robustness and reliability. By prioritizing defensive programming principles, the Traffic Light Controller project aims to deliver a highly dependable embedded system capable of accurately simulating real-world traffic light and sidewalk signal operations.

# Conclusion
This project represents a significant effort in developing an embedded system that not only achieves its primary goal of simulating such traffic operations but also incorporates defensive programming techniques to ensure system reliability and robustness. Through iterative design, which is implementing functional piece by piece, it aims to deliver a high-quality solution that demonstrates the effectiveness of defensive programming principles in embedded systems development.

