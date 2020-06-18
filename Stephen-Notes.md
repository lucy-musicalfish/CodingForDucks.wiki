Work time is kept in my excel spread sheet now that is available.

**Installing SFML:**

Trial and error. Found that avc_server and avc_robot had everything you needed to run the thing AAAAAAAHHHHH.

So long as we have the SFML downloaded from website for our bit verson and geany and mingw we are fine. Don't need to copy SFML **dll** files to folder. Just ensure that SFML is in C: else need to change make file DIR to that location.

**REASONS WHY SERVER3.CPP DID NOT WORK:**

When launching the server3.cpp from geany it would run but then when ctr + c in terminal window. The server3.exe would disappear. Turns out the antivirus I have installed was auto-quarantining the server3.exe file. This lead to geany being unable to create a new file with the same name. I solved this by going into my antivirus and restoring and adding an exception for server3.exe. This is the only file that my antivirus was quarantining. I am going to say that it was because server3 required port/ip/something to do with networking and my antivirus was not too happy with this.


**Core Notes**

Have done the core but the equation for robot turning is a bit off. Too fast and robot does not turn enough and hits obstacles. Created a github issue so one of my team mates can solve it.

**Completion Notes**

Downloaded Lucy's robot.cpp code with start on completion. 

When calculating the half array size for stored white bits to determined how centered the white is. Turns out I had the width and height round the wrong way. So I had 2*width + height where it should have been 2*height + width.
Have not created functions of the code yet. Just wanted to get it done (Not done yet). Will put an issue on Github so that my teammates can improve code and turn it into functions. To obey the 80 ; limit and to reduce repetition of code.
Still need to get robot to determine which direction to go when white line is presented to it.


**Getting Core Equation to work**

Rewatched Arthur's lecture 15/16 videos. Found the equation. Added to code. Works great. Thanks Arthur! Uploaded code to github. Did some testing too and found best match. Robot selected row may need to be changed to cameraView.height- 10 so it will also see the 10th row in front no matter the cameraView size.

**Change how our robot looks**

I made the robot look like a duck. I know that tutors use base version of server3.cpp but hopefully we can get them to download our version. I DID NOT change the x,y coords of the robot at all. Wilson still needs to get through the maze without cheating.

**Challenge Code Ponders**
Got the robot to turn round first two corners but not stuck on U turn. Had an issue of turn speed too fast so robot caught the next wall and kept turning. Fixed by turning turn speed down. Tried making it so when robot only had right way it turned left but this made it get stuck in a left right left right run sequence forever... 

changed the robot to detect red on each side. If there is red in front of it then it should turn in a direction that does not have red on the left or right. If red on all three sides then do a U-turn. 

Got rid of that plan and started a new with robot only checking left and front. Then found the sleep function which made turning round the left U bend so much easier. Challenge now fully works.