Personal log of what I do

Until we get a file for actually storaging what we have done so I don't forget
---------------------------------------------------------------------------
|Date  |Start Time | End Time | Duration | What I did        | Resolution |
---------------------------------------------------------------------------
|3/6/20|2:30pm     |3:00pm    |0.5 hours |Updated the read me|-none-      |
---------------------------------------------------------------------------
|4/6/20|11:00am    |12:00pm   |1 hours   |Tried getting SFML |Failed      |
---------------------------------------------------------------------------
|4/6/20|5:00pm     |10:00pm   |5 hours   |Tried getting SFML to work along with tutor help| failed bad unknown reason why won't work|****
---------------------------------------------------------------------------
|5/6/20|11:00am    |2:30pm    |3.5 hours |Finally got SFML to work. Had Lecturer help|Turns out antivirus was the trouble|
---------------------------------------------------------------------------
|6/6/20|10:00pm    |11:00pm   |1 hour    |Was trying to get server to allow which map to run| Turns out I missed the detail about the standard server3 file being used in marking|
---------------------------------------------------------------------------
|8/6/20|10:00am    |10:30am   |0.5 hour  |Allowed user to pick what robot version they want to run|Successful addition|
---------------------------------------------------------------------------
|8/6/20|1.30pm     |2:30pm    |1 hour    |Got a rough core code working | Uploaded the file to the robot-update-0.1 for team|
---------------------------------------------------------------------------
10/6/20|11:30am    |1:00pm    |2 hours   |Got linux install instructions working|Can now install on linux systems|
---------------------------------------------------------------------------
11/6/20|10:00am    |1:00pm    |2 hours   |Started completion code|Figuring out how to make robot follow line on right or left side|
---------------------------------------------------------------------------

Installing SFML:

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

