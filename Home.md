# Final Project- Teapot (10 pts)

# By: Olivia Lohre, Chrissy Witt and Spencer Givan
# Summary (.5 pts)
For the final project, we had to design and build a functional system that had a receiving signal and transmitted response, so a teapot was designed that runs based on the input from a photo-resistor and a time code. The goal of this is that it would be able to run in the morning when the sunlight entered the kitchen, the photo resistor reads the light, which would set off a pair of motors. These motors are what would push down the button to start heating up the water, just in time for the user to come down and fill their cup for their morning tea.

# Design Description (2 pts)
Could technician build your design based on this documentation?
Engineering drawings, code, and assembly instructions are complete and correct

## Project Design
![final-project](https://user-images.githubusercontent.com/46691734/56774721-f16ecc80-6791-11e9-96fe-205365251573.jpg)

1) For our design, we used our Arduino, two servo motors, a photo resistor, wires and two toothpicks to make the project work. We first began by creating a code that would allow our Arduino to control the two servo motors, based on the input it received from our photo resistor. When the Arduino received the proper reading, it would tell the two servo motors to rotate 110 degrees from the resting position one time before going back to 0 degrees and stopping. These servo motors were placed about 2-3 inches apart, facing each other, and we glued two toothpicks between the motors to connect them. They were located about 2 inches away from the teapot, which starts once the button on the bottom of the teapot is pressed down. When the servo motors turned, the toothpicks would press down the button on the teapot, prompting it to start. For additional support, each servo motor was placed on a folded piece of paper allowing some give when the button was pressed, while a piece of cardboard was glued to the back of it for resistance.

## Circuit Design
![final-circuit](https://user-images.githubusercontent.com/46691734/56774563-3b0ae780-6791-11e9-8d40-30b18bd6a1cf.jpg)

1) Staring with the motors, the connection cable includes 3 chords to be hooked up: the orange is the signal wire, the brown is the ground and the red is the power. Putting these into the breadboard both the ground and power should be put into their corresponding rails while both of the signal wires should be placed into two of the digital pins (pins 8 and 9 above). From the Arduino, the 5V and ground should be connected to the breadboard.
2) The photo resistor should be connected as shown in the above circuit. Using the 10K ohm resistor, one end should be connected to the ground rail while the other end should be put in the same row as both the photo resistor and a connecting wire to analog pin A0. In a separate row, the photo resistor should be connected to the voltage rail.
3) The batteries should be placed in their battery pack and put into a location near the circuit as it will be plugged into the Arduino uno board to allow the motors to run without being plugged into the computer.

## Code Design
<img width="1250" alt="final-code1" src="https://user-images.githubusercontent.com/46691734/56775028-3a735080-6793-11e9-9506-3e0b6c2b0e24.PNG">

1) For the code, we used an if else statement to tell the Arduino if the photo resistor detected a value of 800 of greater to turn the servo motors on. Within that if statement, we used a counter to ensure the motors would only rotate once and stop (rather than continuously pushing the button). We then set the delay to 18 hours so that the loop would not run again while it was still daylight outside, which would trigger the whole process. The else statement signaled the voltage being sent to the motors to be low, meaning they would not move, if the value read by the photo resistor was below 800. The final delay set the arduino to recheck the sensor values controlling the if else statement every 5 seconds.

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
1) In order to push the lever down, both of the motors have to be moving at the same time and angle in opposing directions. With the SunFounder motors only rotating from 0-180, additional testing were required to be able to reverse the movement for one of the motors. Using the code above, there were a lot of challenges in regards to figuring out a way to reverse the action of the original motor. The solution found was an additional line in the code that subtracted the input angle from 180. With this, and more testing, we were able to agree on 110 degrees for the perfect angle of rotation.

### Photoresistor
1) With the purpose of this component being to only allow the system to run when sunlight hits the board, testing was required to find a threshold to differentiate the light waves. The threshold we found in the serial monitor, using a serial.print command, in Arduino for a darker setting was below the value 600, room light was around 640-770, and direct sunlight (or sunrise lighting) was above 800. We also found that if the photo-resistor was placed in the window where the sun could hit it best, the more accurate the readings are and the more likely the teapot would start 2 minutes after the official sunrise time.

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

We conducted nearly 50 tests involving light sensitivity and motor position. For the lighting tests, we mainly used a light from our phone, room lighting, and used the window in my dorm room for the sunrise position. The conclusion we came to was when the photo resistor read more than a value of 800, the circuit initiated the motors to turn. For the motor position we had to try several values, and the final position we decided on was a 110 degree turn.