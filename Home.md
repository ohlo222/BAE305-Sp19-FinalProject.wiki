# Final Project- Teapot (10 pts)

# By: Olivia Lohre, Chrissy Witt and Spencer Givan
# Summary (.5 pts)
Is the summary of appropriate length? Does it describe the project and results?

For the final project, we had to design and build a functional system that had a receiving signal and transmitted response, so a teapot was designed that runs based on the input from a photo-resistor and a time code. The goal of this is that it would be able to run in the morning when the sunlight entered the kitchen, the photo-resistor reads the light, which would set off a pair of motors. These motors are what would push down the button to start heating up the water, just in time for the user to come down and fill their cup for their morning tea.

# Design Description (2 pts)
Could technician build your design based on this documentation?
Engineering drawings, code, and assembly instructions are complete and correct

## Project Design
![final-project](https://user-images.githubusercontent.com/46691734/56774721-f16ecc80-6791-11e9-96fe-205365251573.jpg)

1) For our design, we used our Arduino, two servo motors, a photo resistor, wires and two toothpicks to make the project work. We first began by creating a code that would allow our Arduino to control the two servo motors, based on the input it received from our photo resistor. When the Arduino received the proper reading, it would tell the two servo motors to rotate 180 degrees one time before stopping. These servo motors were placed about 2-3 inches apart, facing each other, and we glued two toothpicks between the motors to connect them. They were located about 2 inches away from the teapot, which starts once the button on the bottom of the teapot is pressed down. When the servo motors turned, the toothpicks would press down the button on the teapot, prompting it to start.

## Circuit Design
![final-circuit](https://user-images.githubusercontent.com/46691734/56774563-3b0ae780-6791-11e9-8d40-30b18bd6a1cf.jpg)

1) 

## Code Design
<img width="1250" alt="final-code1" src="https://user-images.githubusercontent.com/46691734/56775028-3a735080-6793-11e9-9506-3e0b6c2b0e24.PNG">

1) For the code, we used an if else statement to tell the Arduino if the photo resistor detected a value of 800 of greater to turn the servo motors on. Within that if statement, we used a counter to ensure the motors would only rotate once (rather than continuously pushing the button). We then set the delay to 18 hours so that the loop wouldn’t be ran again while it was still daylight outside. The else statement just told the motors to remain on low if the value was below 800, and it had a delay to check again every 5 minutes or so.
*images of code*

# Testing Description (1.5 pts)
Could another test engineer replicate your tests?
All test equipment specified (model numbers) and procedures fully described
## Materials
- Hamilton Beach Electric Kettle (40998)
- 2 SunFounder 55g Metal Gear Digital RC Servo Motor High Torque (B01KZKOIZC)
- Arduino Redboard (DEV-13975)
- HoodDeal Photo Light Sensitive Resistor Photoresistor Optoresistor 5mm (HD-1104)
- Breadboard (PRT-12002 ROHS)
- Elegoo 120pcs Multicolored Dupont Wires (EL-CP-004)
- Battery Holder - 4xAA to Barrel Jack Connector (PRT-09835)
- E-Projects 10K Ohm Resistors, 1/4 W, 5% (A-0001-E09)
- Toothpicks
- 4 AA Batteries

## Procedure
### Motors
In order to push the lever down, both of the motors had to be moving at the same time and angle in opposing directions. With the SunFounder motors only rotating from 0-180, additional testing was required to be able to reverse the movement for 
1) As following the code above,


### Photoresistor
With the purpose of this component being to only allow the system to run when sunlight hits the board, testing was required to find a threshold to differentiate the light waves. The threshold we found in the serial monitor in Arduino for a darker setting was below the value 600, room light was around 640-770, and direct sunlight (or sunrise lighting) was above 800. We also found that if the photo-resistor was placed in the window where the sun could hit it best, the more accurate the readings are and the more likely the teapot would start 2 minutes after the official sunrise time.

serial.print command 

# Design Decision Discussion (2 pts)
Could competent engineer build on top of your design with modifications to provide different capabilities?
Design decisions are described completely. This is an excellent reference design for this type of system

Our design was fairly simple, and could definitely be replicated and improved upon. One way to do so would be to hotwire the electrical system that plugs into the wall, and attached a switch for a wireless starter that could be a remote of sorts. The idea behind this would be that the user would be able to start the brewing process from anywhere with just the push of a button. Another potential idea for improvement would be to include a real time clock (RTC). This would have potential to run the system on its own at any specified hour. This would serve as either a backup system in the morning if there is some whether interference shielding the light from coming in the window, or it could serve an addition feature that could signify the water to boil at night when it otherwise would not.

# Test Results Discussion (2 pts)
Are the capabilities of the system described? Where would this design work? How well does it work? What are its limitations? What can it not do? (It is clear what the system can do, cannot do, and where it works best)

This system is able to take the reading of a sun ray through the use of a photoresistor and signal the motors to turn to push down the lever on the teapot, starting the brewing process. The system has been modified to only allow an action to be preformed once a light threshold has been met. This threshold differentiates between the 

# Testing Results (1.5 pts)
Were the test results described correctly? Were the proper tests performed to measure system capabilities?
Proper tests were conducted and results clearly documented

Here goes my best BS

We conducted nearly 50 tests involving light sensitivity and motor position. For the lighting tests, we mainly used a light from our phone, room lighting, and used the window in my dorm room for the sunrise position. The conclusion we cam to was when the photoresistor read more than a value of 800, it initiated the motors to turn. For the motor position we had to try separate values, and the one position we came to was that the motors can turn around 120 degrees.

honestly dont know if this is a section but lmk what you think. i just copied everything over from the rubric.

