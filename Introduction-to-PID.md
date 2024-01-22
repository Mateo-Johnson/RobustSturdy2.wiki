To tune your PID values, it is a fairly straightforward but long process. If you have a tank drivetrain, firstly why are you even here, but secondly, you can just use SysID to find your PID values. For swerve drive it is more complicated, as we need a set of constants for turning and driving. Luckily, when you find the constants they will not change, unless something changes about your robot physically. So what even are PID constants? A PID controller is a big fancy equation, where you plug in three (sometimes four) values, and then a target position and a starting position, and it outputs the correct motor outputs to turn/move it to that point. Before we get to that though, lets get some definitions out of the way. E is error value, or in more simple terms, just how far away the robot is from the target point, whether that be rotational or translational. P is the proportional term, and it controls the robots movement until E has reached zero. I is our integral term, meaning that it controls the small bits of movement and adjustments after P is done with movement. For a simple of example of P and I, the example I generally use is: Imagine you have a apple hanging on a rubber band 1m from the side of a table. Your error in this case would be exactly 1m, assuming you want to get the apple up to the table. The P term moves the apple to around 0.95 or 0.97m, but not quite all the way there. The I term handles the rest of the movement to get your apple onto the table. The last term, D is our derivative term, and it is used to calculate and move back from overcorrections. Returning to our previous example, if the apple moves up to 1.4m, then the D term is responsible for deciding how far to move it back down so that it reaches exactly 1m. F is simply a constant, you can make it anything you want, but the WPILib PIDController class doesn't use it. Next, it's my favorite part! Formulas! **Note that kP, kI, kD and kF simply represent your constants values for each.**
- P=kP*E
- I=kI*ΣE
- D=kD*(d/dx)E
- F=kF
- Output=P+I+D(+F if you really want to) 

NOW ITS TIME TO ACTUALLY TUNE THESE VALUES FOR YOUR ROBOT!! THIS IS THE TUNING FOR THE TURNING (THAT'S LOWKEY A FIRE NAME)
1. Go into src/main/java/frc/robot/drivetrain/commands/TurnToAngle.java, and change the values of tP, tI and tD to zero.
2. Create a google sheets document/excel sheet and create three columns named P, I, and D. 
3. Set your robot down on a flat surface, with enough space for it to spin.
4. Enable your robot, deploy robot code, and hold the A button (or equivalent) on your controller.
5. The first time, with all your values set to zero, the robot should spin in circles.
6. Set tP to 0.00001, and write that down on your sheets document
7. Slowly increase the value, I generally increase it by deleting a zero until the robot moves, and document these in your sheet.
8. Once the robot turns, move tP up by very small values until the heading on smartdashboard is at 86-88.
9. Now do the same process on the kD coordinate or the kI coordinate, whichever you like, but only change one at a time so you can pinpoint the effects of changes easily.
10. Once you the value is close enough to 90 for your liking (I generally go for 90 on the dot because I hate myself), then you can stop with the rotation tuning and move on to the translation tuning.

ITS THE TUNING FOR NOT TURNING!!!!!! THE HARD PART :(


