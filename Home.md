Welcome to the Chuja_Toy_LED_Matrix wiki!

Justin Chu
Dr. Jamieson
ECE387
5/13/2022

The toy that I will be creating will be a kids video game using the led matrix and interactive controls using tilt sensors. The game that can be played on the LED matrix will be snake, a simple and common game that involves a snake that eats food and grows larger, while trying to avoid hitting the walls or itself. The game will be played by using a tilt controller that I dub the "lollipop controller". Tilting the lollipop controller will allow you to control the direction of the snake that is displayed on the LED matrix. Touching the walls or the snake body will end the current game and start a new one. 

**Introduction**
The following report will describe the design choices and process for the snake game mentioned above. It will describe the components used, specifically the LED matrix and tilt sensors, and will describe the choices made in the code for the game. There are also links to demonstrations of the progress of the project hosted on youtube, as well as images of the current project design. The report will also include references to the datasheets and libraries used, as well as a section for improvements to the project.

**Component Descriptions**
The LED matrix I used to display the visuals of the game was the SAINSMART LEDuino 16x16 matrix. This matrix uses the World Semi 2812b IC led. This LED matrix can be explained in more detail in this wiki that I created: https://github.com/Chuja1/LED-Matrix . 
The datasheet for the WS2812b led can be found here: https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf
The tilt sensors that I used were the DFR0830 gravity tilt sensor. This sensor was purchased on digikey and the link and datasheet can be found here: https://www.digikey.com/en/products/detail/dfrobot/DFR0830/15283073
