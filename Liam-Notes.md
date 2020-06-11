Notes belonging to Liam

3RD June. 12 to 1pm. setting up geany for the project. We had group planning along with getting our roles in order.
-------------------------------------------------------------------------------------------------------------------
4TH June. 12 to 1:30pm. tried getting SFML working with my current version of mingw. It doesn’t work. Suspected causes are wrong SFML version or an installing error.
--------------------------------------------------------------------------------------------------------------------
5th June. 2pm to 3pm. Tried to set up SFML again, followed the instructions but I must have missed a step because I am getting the same error. Currently trying SFML 32. suspecting this is the wrong one.
---------------------------------------------------------------------------------------------------------------------
7TH June. 12 to 2pm. Unsuccesful in my installation attempts once again. Reinstalled SFML and am getting a different error with the file path, which i was unsuccessful in fixing.
-------------------------------------------------------------------------------------------------------------------
8th June. 1pm to 2:30pm. Team meeting once again. Had group discussion. Attempted to get SFML working. Was successful in changing paths for SFML and moved it to my c drive. Still getting error and the code will not make.
--------------------------------------------------------------------------------------------------------------------
10TH June. 1pm to 2:30pm. Team meeting, discussed Tasks. ran the robot.cpp again, got SFML error. checked the files to see if i had missed anything, i had missed turning two "robot" into robot.exe, ran the code again and another error came up. i checked the file location of the SFML and found out that it was actaully 2 SMFL files deep, so i moved everything back one and then ran the code once again. this time it didnt give me an SFML error, but a error deprecation error for a single line. commented the line out and code works. no idea why that is.
------------------------------------------------------------------------------------------------------------------
11th June. 4pm to about 8:30. Attended lecture. Ran robot.cpp and found out was missing another .exe, was a tough find but SFML is finally wokring perfectly. Ran the robot.ccp and tested to see what issues i could find with the code. stephen put on the issues page on github that it couldnt go faster than a speed of 15 because the turning speed couldnt keep up. i changed the turning speed and madew it a bigger range so that it works. I then changed the robots view to be closer to the robot so that it can follow the line more closely. Pull request been sent. 