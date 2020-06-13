# **Tobys Notes (Oh boy, here we go)**

My Role: Test, Bug Fix, Suggest Improvements, Adding Commits to Github

### **Individual Log (Also available in Excel Spreadsheet)**
3rd June 12:00 to 13:00: Group Planning meeting discussing assigned roles, adding to Github, setting up Geany for Project.
***
3rd June 13:00 to 15:00: Attempted to install and run AVC Project Files unsuccessfully, suspected cause wrong version of SFML/MinGW. Created Github Issue.
***
5th June 11:00 to 13:00: Attempted to run AVC Project Files unsuccessfully, re-installed SFML and MinGW, both 7.3.0 64-bit versions, new error appearing, suspected cause now missing files/wrong environment path.
***
8th June 12:00 to 16:00: Attempted to run AVC Project Files unsuccessfully, corrected environment path, attempted to locate missing files, found a second version of MingGW 64-bit with same prefix as missing file, found missing file in other version of MinGW and moved to folder of MinGW that was being used. Fixed current issue, new issue appeared, due to another missing file (This is a bit of a common problem). Updated Github issue.
***
10th June 10:00 to 10:30: Attempted to run AVC Project Files successfully, found 'missing' file: 'libstdc++-6.dll', wasn't actually missing but Geany had found a copy of the file in my Downloads folder and was attempting to use that file instead of the one in my AVC_Robot and AVC_Server folders, deleted copy and program ran without issue.
***
12th June 13:45 to 19:00 Began adding to Completion code, aiming to finish today.
***
12th June 20:00 to  21:00: Continued trying to add to Completion code, came up with ideas for improving Completion but couldn't implement, mainly due to lack of skill with c++). Updated Github Issues Branch with ideas.
(Additional Note: Had help from tutor from 17:15 to 19:00 and 20:00 to 20:45)
***
13th June 11:00 to 12:00: Spent some more time trying to add to Completion code, tried to move the detection area for white pixels closer to the robot, to stop the robot from cutting corners and coming up on the first T-junction on an angle, but couldn't implement. Planning on working on Completion further later today with Liam.
***
13th June 20:00 to 21:00: Worked with Liam with aim to finish Completion. Had help from one of Liams friends. We created a loop where if there was no white detected anywhere in the detection array, the robot would set the speeds of motorR and motorL to 20 and -20 respectively, however this created issues with turning at the first T-junction, so we reversed the values to -20 and 20 respectively. This solution worked, and with our code at the time the robot made it to the second to last corner, but reached this corner on an angle, and didn't detect the white line to its right as a result, causing it to do a 180 degree turn and start moving back towards the start. We tried changing the detection array to only detect white lines in the bottom corners close to the robot, and would thus start turning around corners much closer to them, stopping the robot from cutting corners. This worked well and improved the consistency of the robot, but it still couldn't make it around the second to last corner. We tried increasing the turning speed of the robot by multiplying our current formula by vLeft and vRight for turning left or right, but this made it turn _way_ too fast, so we decreased it to vLeft/15 and vRight/15, which made it more reliable. However, the robot still couldn't get past the second to last corner. The last thing we tried as increasing the size of the detection array so it was slightly further away from the robot, as we noticed the reason it wasn't getting around the second to last corner was that the way it approached the corner meant it didn't even detect the white line to its left, as it was outside the detection arrays area. Increasing the size of the array proved useful, as by increasing it slightly, our robot made it around the corner and to the finish line. Despite the lack of code I managed to add yesterday, the listed ideas proved very useful today, and made finishing the completion much faster.