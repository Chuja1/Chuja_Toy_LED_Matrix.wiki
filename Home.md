Welcome to the Chuja_Toy_LED_Matrix wiki!

Justin Chu
Dr. Jamieson
ECE387
5/13/2022

The toy that I will be creating will be a kids video game using the led matrix and interactive controls using tilt sensors. The game that can be played on the LED matrix will be snake, a simple and common game that involves a snake that eats food and grows larger, while trying to avoid hitting the walls or itself. The game will be played by using a tilt controller that I dub the "lollipop controller". Tilting the lollipop controller will allow you to control the direction of the snake that is displayed on the LED matrix. Touching the walls or the snake body will end the current game and start a new one. 

**Introduction**

The following report will describe the design choices and process for the snake game mentioned above. It will describe the components used, specifically the LED matrix and tilt sensors, and will describe the choices made in the code for the game. There are also links to demonstrations of the progress of the project hosted on youtube, as well as images of the current project design. The report will also include references to the datasheets and libraries used, as well as a section for improvements to the project.

**Component Descriptions**

The LED matrix I used to display the visuals of the game was the SAINSMART LEDuino 16x16 matrix. This matrix uses the World Semi 2812b IC led. This LED matrix can be explained in more detail in this wiki that I created: 

https://github.com/Chuja1/LED-Matrix . 

The datasheet for the WS2812b led can be found here: 
https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf

The tilt sensors that I used were the DFR0830 gravity tilt sensor. This sensor consists of two power lines and a data signal line. The sensor sends a data signal for any position the sensor is in except when the cylinder is level with the ground and the flat side of the sensor is towards the ground. This sensor was purchased on digikey and the link and datasheet can be found here:

https://www.digikey.com/en/products/detail/dfrobot/DFR0830/15283073

**Physical Design**

The game uses an arduino uno rev 3 as the microcontroller of choice for the led matrix. The arduino IDE has a downloadable library called FAST_LED that can be used to easily control the color and location of individual leds on the matrix. The github for the library can be found here: https://github.com/FastLED

The overall design uses 6 data pins from the arduino and is powered solely by the arduino. The setup consists of a single push button and 4 tilt switches utilized as inputs for the microcontroller, and one output pin used to send data to the led matrix. The "lollipop" controller consists of two small cardboard boxes. On four sides of one box, the switches are taped on laterally with each other to surround the exterior of the box. The second box has a thin protruding from it that is taped down. The rod is used to hold the controller and both boxes are taped together to create a controller that can easily trigger the tilt sensors individually. Images of the layout and controller can be seen below.

INSERT IMAGES OF DESIGN HERE
![LollipopController](https://user-images.githubusercontent.com/98716634/168402164-234802b4-9ff0-4f5e-b4bf-b10cbde7d1aa.jpg)
![LEDMatrix](https://user-images.githubusercontent.com/98716634/168402187-330327d3-ae36-45ba-85b5-adb6a9e5ec0f.jpg)


**"Code Design"**

Note that I did not use any resources on how to emulate snake on an Arduino IDE. All code is original and any similarities to online references are merely coincidence.

The code created only uses the additional FASTLED library, with all functions being basic IDE functions or self created ones. The main function of the code is found in the void loop. This portion detects the direction the lollipop controller is being held and sets the course for the snake. After a movement delay, the code then moves the snake in that direction on the matrix. Since the matrix uses an unorthodox numbering method for the leds, a 2-d array was created to navigate which led of the matrix is going to be the new snake head. The code uses many self-made functions to do certain tasks in order for the game experience to go smoothly. These functions include: 

_gameSetup:_ Sets up the kill barrier, redefines variables to default settings, spawns the snake and randomly spawns food. Afterward, the code awaits a button press before starting the game up.

_generateFood:_ Pseudorandomly spawns where the food led will light up using randomSeed() function from arduino and an empty analog pin as input. The code will keep generating a random position for food so long as the position that it chooses is lit up ie the kill barrier. 

_LEDAllOff:_ turns off all leds of the matrix.

_checks:_ used to check if the snake ate food, touched the kill barrier, or touched itself. If food was eaten, new food is generated and the movement delay is reduced by 10%. If the snake died, the function sets the gameOver variable to true to end the game loop.

_gameEnd:_ Completes the game over sequence by flashing the current snake and resets certain variables to default.

**Demonstrations**

First Tilt Sensor Demo: https://youtu.be/Z01Ras-jwlg

Lollipop Controller Demo: https://youtu.be/TKX2oWch5CM

Full Gameplay Demo: https://youtu.be/b30do5NXetw

**Improvements**

While the game works and can be played, there are still several issues with the product that can be changed with better design and more time and research. The biggest problem is the variance of the tilt sensors. If the tilt sensors are not fully tilted in a direction, they have the chance to start flickering the data signal, which can lead to misinputs in the game. When used properly, this does not come up, but it is difficult to keep steady movements when the snake begins to move faster. Another issue is with the food generation. On rare occasion, the food generator does not generate food, which can softlock the game. Lastly, the lollipop controller has poor wire management and is slightly uncomfortable to use. Creating a central wiring box that can be attached to the bottom of the matrix can improve playability and visual vanity.