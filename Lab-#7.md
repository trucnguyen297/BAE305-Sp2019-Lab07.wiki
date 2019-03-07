# Lab 7 - Sensor and Feedback Control

# By: Kayla Danicki and Truc Nguyen
# Summary
The goal of this lab was to explore line sensors and implement lien following. With the use of light sensors, our goal was to code our robot so that it would follow a black electrical tape path on the ground. Our path for this lab was a U in the format of a UK U. The goal was considered reached when our robot would follow the line and then do a 180 degree turn around when the robot reached the top of the U and could repeat this process four times.
# Materials
* Arduino Robot
* Arduino Software on a laptop 
* Micro USB Arduino Connector Cable
* Black Tape on White Tiles 
# Assembly Procedures
1. Build and wire the robot as described in previous lab.
2. Regather the data found in previous lab for the line sensor. 
3. Open Arduino and write a code. This code should allow the robot to follow the black line. For example, write the code so that the when the left light sensor would read the black tape, the robot would turn left and when the right light sensor would read the black tape. Also, write the code so that the robot would run forward when both light sensors are reading the white tiles. If the robot is not reading the tape and tiles correctly, re-collect the data for the light sensors with a digital multimeter and modify the code accordingly. 
4. Test the code and verify that the robot can follow the line without stopping. 
5. Expand on the code written in step 3 so that the robot will detect the end of the line. In the code, make sure that the robot will detect the end of the line and then start the 180 degree turn. In our code, we did this by making the robot turn one wheel clockwise and the other wheel counterclockwise. 
6. Test the code and verify that the robot will turn when the light sensors both read the black tape. 
7. Modify the code in step 5 so that the robot will turn 180 degrees and then commence following the line again. Do this by changing the speed and duration of the turn. 
8. Test the code and verify that the robot will start following the line again when the robot turns 180 degrees. 
9. Modify the robot’s code so that the robot will be able to travel down and back to its original position twice. 
10. Show the functioning robot to the TA and get verification that the robot is working. 
# Test Equipment 
 * Digital Multimeter (If needed) 
* Pathway out of black tape on white tiles
# Test Procedures
The testing procedure was that the robot must follow the black tape path and turn around and repeat four times. 
# Test Results
The expected final result that we accomplished was that the robot could follow the black tape, then when it reached the end of line, it would turn around to repeat following the line. The loop kept going until we switched off the power of the robot. 
# Discussion
Even though the requirement of this lab was straightforward and short, but to be able to reach the final result. We had to divide the task into three minor tasks to succeed first before succeed the final one. The three minor tasks we made were writing Arduino codes to implement the car to follow the dark line first, then stop at the end of line to rotate for 180 degree, and finally repeat following the line.
While coding the program for our robot, we had some difficulties that it took us multiple trials to recode and retest. The first major problem we had were involving implementing the car to sensor black and white to be able to follow the black tape. This happened because the sensor reading values were not correct, or could be because our robot sensor did not work well. The second problem we had were the robot could not move forward or turn left/right even thought the wheel-motors were rotating. With this problem, we had to test change the speed of the robot frequently  to find out the final correct ones. As well as when the robot need to rotate for 180 degree at the end of the line, the reading values of speed was quite sensitive as it could make the car move out of track easily with too high value, or could not rotate for a full 180 if the values were too low. 
