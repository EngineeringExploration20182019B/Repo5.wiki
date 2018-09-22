## History of bug bot:
For more than a decade ,  researchers at Harvard University have been working on developing tiny flying robots. The United States Defence Advanced Research Projects Agency funded early research  in hopes that it would lead to stealth surveillance solutions for the battlefield and urban situations. Inspired by the biology of a fly, early efforts focused on getting the robot airborne .Flight was achieved in 2007 , but forward motion required a guideline since it was not possible to build control mechanisms on board. UC Berkely robotic researcher nor fearing called the achievement” a major breakthrough” for micro scale robotics.
The modern robots were in factories as industrial revolution , which allowed the use of complex mechanics with small compact motors .In the early 20th century ,the notion of a humanoid machine was developed . Today  , one can envisage human-sized robots with the capacity for near-human thoughts and movement.
The first use of modern robots were in factories as industrial robots –simple fixed machines capable of manufacturing tasks which allowed production with less need for human assistance. Digitally controlled industrial robots and robots using artificial intelligence have been since the 2000s.
 
Fig.1.Harvard ambulatory microrobot
 ![](https://hips.hearstapps.com/hmg-prod.s3.amazonaws.com/images/screen-shot-2018-07-02-at-5-57-54-pm-1530568692.png?resize=768:*)
Fig.2.Housefly robot.
1.Source:
For designing a bug bot we have gone through searching some of information . we have collected sufficient information from the websites in google such as instructables.com and we got some of the bug bots such as phoenix hexapod walking spider robot, walterarduino spider robot, hexa robot and about their working and how we need to construct bug bots.(further information below there are links provided in reference section).

2.Existing Solutions:

 Building an artificial insects to this problem is main way to solve this problem. Hence we are preparing the spider bot for existing problem.


Spider bot:
 We are designing the spider robot for existing problem. this spider bot helps in recognise to existing spiders by making their leg movements by moving forward,backward,left, right and making its own movements other than any other insects. Which helps in museum and science public places by making their models.
 	![](https://pre00.deviantart.net/c411/th/pre/f/2013/361/9/1/spiderbot_by_sime242-d6zlzv3.jpg)
                                                                  Fig.3.


Features:
1.It will automatically move
2.It will detect the obstacles by ultrasonic sensor.
3.It contains some lighting.

Spider bot:	
 This spider bot are used to play by many childrens for fun and enjoy with them.
 
                                                   Fig.4.
Preparing the spider bot by simple steps:
a)	Base:

One-piece that constituting the main body is lightweight composite materials. It is comfortable and cost material in termsofprocessability. The legs are fixed at opposite points to the body to keep center on gravity at midpoint of body. As this is important, while moving, robot had continuouslybalanceitself.Ultrasonicsensor,thebatteryand the power switch is embedded to the front of body and two control circuits, camera and bluetooth module to leftportion.
 Fig.5.Base

b)	Legs:

Each leg of the robot has the same mechanical system and three degrees of freedom (DOF). The legs of the robot, in order to realize all-terrain walking algorithms were designed . Movement axes of one of its legs are as shown in Fig.6.

 
                                                  Fig.6.Motion axes of each leg.   	
          To basic and fast control the system, complicated algorithms and design were avoided. The only difference amongsimilarlegsismotionalgorithm.Thus,theunbalanced energyconsumptionandslowtoacthavebeenprevented.By this method more stable and efficient performance were obtained. As shown in figure 7.

 
                                                              Fig.7.The leg segments.

c)Ultrasonic sensor:

An ultrasonic sensor was used to detect obstacles while moving. Taking samples are transferred to the control board through actuators which may be rotated in certain angles and then has decided to move unimpeded route.

In ultrasonic sensor model, calculated distance value that depending on the acoustic wave motion is utilized . Detailed information about ultrasonic sensor is available in working and principle of ultrasonic sensor. In this project, any barriers were detected provided by emitting acoustic wave using ultrasonic sensor shown in fig.8.


 
                           Fig.8.Ultrasonic is placed on front of robot to detect obstacle.


c)	Overall structure:
This fig.9. shows the overall structure of the spider bot after completion of all steps.(further information follow web links provided in reference section under heading of existing solutions).

 
                                                     Fig.9.Overall structure

3.DIY’s:
DIY’s means Do It Yourself projects. These projects are done for our reference or for our-self because for our confidence and about extra knowledge. We gone through some DIY’s project how to build cockroach and how the motors work and how to control speed of servo motors and working of ultrasonic sensor. 
1.cockroach robot:
 
Fig. Cockroach robot


Features of cockroach robot:
•	It has a jointed exoskeleton and a soft shell that allow it to shape, shift and move through small spaces.
•	The cockroach robot weight about 77.5gm and length is about 18cm.
Tools used to design:
* Soldering gun
* Solder
* Hot glue gun
* Wire cutters
* Small vibrating dc motors
* Capacitor
Functions of cockroach robot:
* They are equipped with tiny microphones and cameras so rescue teams could more easily search for people after a disaster.
* They have more ability to turn, jump, and climb.
Cost:
* 50$ for parts[0r 100$ for kit]
Difficulty:
* 4 out of 5
Web link(theverge.com)

4.Components and sub-components:
1.Arduino pro mini
2.DC-DC(12-5v/3A output)
3.HC-06 Bluetooth module(option)
4.SG90 servo motors
5.3000mha Li battery(DC12300, 90x43x17mm)
6.12v Jack
7.680 Ohm ¼ watt 5% Resistor
8.3mm Blue LED
9.Tactile Switch
10.5x7cm perfboard
11.Ultrasonic Sensor
Some male and female pin headers
Small guage wire(solid or stranded)

Arduino pro mini working principle:
Arduino is a dev board based on AVR ATmega328 microcontroller. Microcontroller is a small single-core computer-on-chip. It runs the commands stored in flash memory, interacting with GPIO or calculating something. Microcontrollers may be programmed to emulate the functions of digital logic gates (AND, OR, NAND, NOR, etc.) in addition to a wide variety of combinational and multivibrator functions. The only real limits to what a microcontroller can do are memory (how large of a program may be stored) and input/output pins on the MCU chip.
Servo motor working principle:
A servo consists of a Motor (DC or AC), a potentiometer, gear assembly and a controlling circuit. First of all we use gear assembly to reduce RPM and to increase torque of motor. Say at initial position of servo motor shaft, the position of the potentiometer knob is such that there is no electrical signal generated at the output port of the potentiometer. Now an electrical signal is given to another input terminal of the error detector amplifier. Now difference between these two signals, one comes from potentiometer and another comes from other source, will be processed in feedback mechanism and output will be provided in term of error signal. This error signal acts as the input for motor and motor starts rotating. Now motor shaft is connected with potentiometer and as motor rotates so the potentiometer and it will generate a signal. So as the potentiometer’s angular position changes, its output feedback signal changes. After sometime the position of potentiometer reaches at a position that the output of potentiometer is same as external signal provided. At this condition, there will be no output signal from the amplifier to the motor input as there is no difference between external applied signal and the signal generated at potentiometer, and in this situation motor stops rotating.
Ultrasonic sensor working principle:
Ultrasonic waves are waves with frequencies above the frequency of the sound waves of more than 20 KHz. As it has been mentioned that the ultrasonic sensor consists of an ultrasonic transmitter circuit called ultrasonic transmitter and receiver circuit called a receiver. Ultrasonic signals generated will be emitted from the ultrasonic transmitter. When the signal on an obstacle, then the signal is reflected and received by the ultrasonic receiver. Signal received by the receiver circuit to be sent to the microcontroller circuit further processed to calculate the distance to objects in front of it (the field of reflection).
Table: Information Collected various sources
Components used in mechanical	Components used in electronic	Principle/mechanism identified
	Arduino pro mini board	Work as micro controller
	Ultrasonic sensor	Acts as sensor
Servo motors		Converting electrical to mechanical

5.Collecting the information of recent enough:
Yes, we have collected information of recent enough for our given problem to solve.

6.Direct solutions for the need statement:
Artificial insect robot OR bug bot is the need statement of the problem. So we are preparing artificial insect robot which can solve this problem . This spider bot are used any insect museum and in any public science places. This spider bot can mimics the act of original spider and looks like that of spider. And it’s movements are similar .

1.PHEONIX HEXAPOD WALKING ROBOT:
The Pheonix Hexapod Robot has a more natural looking, more articulate leg and body design .The three DOF (degree of freedom) leg design means this robot can walk in any direction! The robot uses 18 Hitech HS-645 servos. Therobot is made from ultra-tough high quality aluminium servo erector set brackets. Note , this robot ,as cool looking as it is, does not have the pay load carrying capability of the other hexapods available from lynxmotion.(follow links given below in reference under different bots)


 
                           Fig.10.Pheonix Hexapod Sensor

2.WALTER ARDUINO ROBOT:
1. Walter Arduino robots can avoid obstacles using HC-sr04 ultrasonic sensors.
1. To add character as a bug , Walter also a photovore, means he is attracted to light. Photo diodes are used to detect light.There are random values generated in the arduino sketch to make Walter decides when he wants to stop  to rest , and also to randomly changes his gait speed . and it may cost about Rs 35.

It is an model of an insect , intend to have tact each button under each of Walter’s feet so he would have a surface sensors. But the battery (a portable power ban for smart phones)  ironically the weight of the robot is not enough to able to press the upside down button.

 
                                         Fig.11.Walter  The  Arduino  insect  robot.
3.HEXA ROBOT :
The bot takes the plant for walks and announces when it needs to be watered….        
Hexa , developed by the Beijing-based Vincross,is a six-legged bot with 19 servos ,infrared and 720p camesras a customizable linix-based OS , and big ambitions .The new robot mod ,developed by vincross robotics sun tianqi ,is “an installation project of a walking succulent plant ‘’hexa  optical and spatial sensors allow it to watch and learn from the world around it ,and allow you to create interesting and intelligent functionality.
 
                                          Fig.12.Hexa plant carrying robot.


7. Relevant Ideas:

1)	We got information and ideas on how to prepare, use,  work the bug bot and mainly we got how to build the bug bot step by step procedure upto last step in instructables web page link .link(https://www.instructables.com/id/DIY-Spider-RobotQuad-robot-Quadruped/).

2)	We got information how to build the spider bot in video searched through youtube.web page link(.https://youtu.be/fiQbOWvqVco). And here we got about proper ideas to build the spider bot.


3)	For to detect the obstacles in front of the spider bot we need to use the ultrasonic sensor because to detect the obstacles and move in different actions other than in the way of obstacles we got this information from instructables . web page link(https://www.instructables.com/id/Hex-Bug-spider-with-a-brain-autonomous-robot/).

8.Cost estimation:

       1.Arduino pro mini -230/-
       2.DC-DC(12-5v/3A output)-
       3.HC-06 Bluetooth module(option)-240/-
       4.SG90 servo motors-130/-
       5.3000mah  Li battery(DC12300, 90x43x17mm)-200/-
       6.12v Jack-
       7.680 Ohm ¼ watt 5% Resistor-1/-
       8.3mm Blue LED-10/-
       9.Tactile Switch-2/-
      10.5x7cm perfboard-90/-
      11.Ultrasonic Sensor-5,000/- or ir detector-200/-



References:
1.Fig.4.-https://therobotrebellion.com/products/electric-spider-robot-toy-diy-kit.
2.Fig.3.-https://www.instructables.com/id/DIY-Spider-RobotQuad-robot-Quadruped/.
Journals and Books :                                                                                                                     
3. U. Saranli, M. Buehler, and D. E. Koditschek, “Rhex-A simple and highlymobilehexapodrobot,”Int.J.Robot.Res.,vol.20,pp.616-631, 2001.
4.SIRVENT: Sistema reconfigurable para la navegaciónbasadaenvisiónderobotscaminantesyrodantesenentornosnaturales.[Online]. Available:http://www.iri.upc.edu/project/show/42.
5.Robot	insect	'Genghis'.	[Online].	Available:http://www.sciencephoto.com/media/344230/view  6.B.L.Luk,D.S.Cooke,S.Galt,A.A.Collie,andS.Chen,“Intelligent legged climbing service robot for remote maintenance applications in hazardous environments,” Robotics and Autonomous Systems, vol. 53, pp. 142-152,2005.                    7.K. Berns, V. Kepplin, W. Ilg, and R. Dillmann, “Experiments with a stereo camera head for the local navigation of LAURON III,” ForschungszentrumInformatik Karlsruhe, Germany,1993.

1.Source:
a.https://ephjournal.com/index.php/se/article/view/685
b.https://www.instructables.com/id/DIY-Spider-RobotQuad-robot-Quadruped/                                                  c. https://www.instructables.com/id/DIY-Spider-RobotQuad-robot-Quadruped/                            d.https://youtu.be/fiQbOWvqVco                                                                                 e.https://www.electrical4u.com/what-is-servo-motor/
f.https://www.arduino.cc/                                                                                                 g. U. Saranli, M. Buehler, and D. E. Koditschek, “Rhex-A simple and highlymobilehexapodrobot,”Int.J.Robot.Res.,vol.20,pp.616-631, 2001.

3.DIY’s

1. https://www.instructables.com/id/DIY-Spider-RobotQuad-robot-Quadruped/
2.  https://www.instructables.com/id/DIY-Spider-RobotQuad-robot-Quadruped/
3. https://youtu.be/fiQbOWvqVco
4.https://www.universal.robots.com/applications
5.https://www.robotics.com
6.https://www.blog.robotiq.in
7.https://www.scribd.com/…project-report.

Different type of bug bots:
1.http://www.lynxmotion.com/c
# 