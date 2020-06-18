**INSTALL:**

**CUSTOM ROBOT ICON MUST HAVE YES YES!!!**

HELLO Tutors & Arthur!!! Today is a good day. For we all know how much the ECS department (aka Arthur and the Tutors) LOVE. DUCKS. We here at CodingForDucks have decided that the simple robot icon was too boring. So I have spent some time changing the robot icon. Now I know I had to change the server3.cpp file which is against the marking code. BUT I promise you, promise you that I did not touch the robot x,y coords at all the robot still has to make its way through the maze. Otherwise it is too boring

BUT please download our server3.cpp and Wilson.png for an AMAZING robot icon and place them in the AVC_server folder that you have. 

**Install Instructions for Windows Using Geany:**

**Step 1:**

Go to https://www.sfml-dev.org/download/sfml/2.5.1/ and download the MinGW 64 bit version. Unzip this file into C:\ (If you can't exact here, anywhere is fine. I will explain what to do in later steps). At the same time download the MinGW 7.3.0 version located in the red warning box as these version MUST MATCH in order for SFML to work.

**Step 2**

Extract MinGW 7.3.0 64 bit version to C: drive e.g. C:\mingw64 . Next search "system environment variable" open the window. Click "Environment Variables" button. In System Variables select "Path" and click edit. Click New and add the Path location for mingw64 bin folder e.g. C:\mingw64\bin. Click OK 3 times. We can check that we have installed MinGW correctly. Open powershell and type g++ --version. It should say we have version 7.3.0. If a red error appears try restarting your computer as the new system variable might not be activated yet. Try powershell again with g++ --version and you should see the version shown as 7.3.0.

**Step 3:**

Download the AVC_Win10.zip from the attachments in Assignment 3 page. Extract this to any file location you want E.G. C:\User\Documents\ENGR101\Assignment\Project3\ You will have two folders AVC_robot and AVC_server. Ensure that there are no spaces in the path name you are extracting to. Next go to CodingForDucks' github and download robot.cpp and replace robot.cpp in the AVC_robot folder.

**Step 4:**

In AVC_robot open the "makefile" with Geany. Where it says DIR = C:\\SFML by default SFML extracts to SFML-2.5.1 change C:\\SFML to C:\\SFML-2.5.1 or where you extracted SFML to e.g. C:\\Users\Stephen\Downloads\SFML-2.5.1. In the make file where it just says robot: (line 5) add the extension .exe onto the name e.g. robot.exe: . Do the same for line 6 where it has robot by itself. 

Repeat the above step for the AVC_server "makefile".

**Step 5:**

Delete the server3.o and server3.exe from their folder (if they exist). Delete the robot.o and robot.exe from their folder (if they exist).

**Step 6:**

From where you extracted SFML-2.5.1, Copy all the .dll files from the bin folder. Paste and replace the .dll files in both AVC_server and AVC_robot.

**Step 7:**

Open server3.cpp from the AVC_server folder with MinGW. Open up the Build drop down menu and then click "Build Setting Commands". Where it says Independent commands. Set the Make as mingw32-make. Click Ok.

**Step 8:**

With server3.cpp still open, click build and then make, or Shift + F9. Click Execute and the server program will start. Allow it through your firewall with public/private at least public access. It will most likely be a white program that has a loading icon as the mouse this is all good. It will then load the map and await the robot to start.

**Step 9:**

While the server program is still running. Open robot.cpp from AVC_robot in a new Geany window. Geany will still have the custom make commands saved in its build option. All you need to do is build and then make, or Shift + F9. You then need to execute robot.cpp (F5 by default). May need to execute twice to run the program.

In our version you need to select which map mode you want (core, completion, or challenge). The robot will then start to move on its own.

**Install Instructions for Linux Using Geany:**

**Step 1:**

Go to sfml-dev.org/download/sfml/2.5.1/ download the Linux 64 bit version, it downloads a zipped file. Extract it to where you want it be. For me after I extracted the SFML zip file the file location was: /home/thessmstep/ENGR101/SMFL-2.5.1

**Step 2:**

Download AVC_Linux from the Assignment 3 page and extract it to where you want it. Open up AVC_server folder located inside this file. Open the makefile with Geany. Where it says SFML = PATHFILE. Make the PATHFILE equal the location where you extracted SFML too. In this case: SFML = /home/thessmstep/ENGR101/SMFL-2.5.1 . Do the same for AVC_robot's makefile.

**Step 3:**

Open server3.cpp and make the file (build, make or just shift + F9). Now execute the file. Now open robot.cpp in a new Geany window. Make robot.cpp and then execute it also. The robot should now be functioning.


**Updated Install instructions Have a read**


**INSTALL:**


**CUSTOM ROBOT ICON MUST HAVE YES YES!!!**


HELLO Tutors & Arthur!!! Today is a good day. For we all know how much the ECS department (aka Arthur and the Tutors) LOVE. DUCKS. We here at CodingForDucks have decided that the simple robot icon was too boring. So I have spent some time changing the robot icon. Now I know I had to change the server3.cpp file which is against the marking code. BUT I promise you, promise you that I did not touch the robot x,y coords at all the robot still has to make its way through the maze. Otherwise it is too boring

BUT please download our server3.cpp and Wilson.png for an AMAZING robot icon and place them in the AVC_server folder that you have.


**Install Instructions for Windows Using Geany:**


**Step 1:**


Go to https://www.sfml-dev.org/download/sfml/2.5.1/ and download the “GGC 7.3.0 MinGW (SEH) – 64-bit” version of SFML. Unzip this file into C:\ (If you cannot extract here, anywhere is fine. I will explain what to do in later steps). At the same time download the “MinGW Builds 7.3.0 (64-bit)” compiler version located in the red warning box as the versions MUST MATCH for SFML to work.


**Step 2**


Extract MinGW 7.3.0 64-bit version, the folder name should be “x86_64-.3.0-release-posix-she-rt_v5-rev0”. Copy the folder that is inside this folder named “mingw64” to the C: drive e.g. C:\mingw64. THIS MUST BE IN THE C: DRIVE
Next search "system environment variable" open the window. Click "Environment Variables" button. In System Variables select "Path" and click edit. Click New and add the Path location for mingw64 bin folder e.g. C:\mingw64\bin. Click OK 3 times. We can check that we have installed MinGW correctly. Open powershell and type g++ --version. It should say we have version 7.3.0. If a red error appears, try restarting your computer as the new system variable might not be activated yet. Try powershell again with g++ --version and you should see the version shown as 7.3.0.


**Step 3:**


Download the AVC_Win10.zip from the attachments in Assignment 3 page. Extract this to any file location you want E.G. C:\User\Documents\ENGR101\Assignment\Project3\ You will have two folders AVC_robot and AVC_server. Ensure that there are no spaces in the path name you are extracting to. Next go to CodingForDucks' github and download robot.cpp from the master branch and replace robot.cpp in the AVC_robot folder.


**Step 3a: (OPTIONAL, lets robot be a duck)**


This is a completely optional step, but we have made our robot look like a duck. To get the robot to look like a duck. Download our server3.cpp file and Wilson.png. Please note we have only changed the image. Put these two files into the AVC_server folder. Our code works with the base server3.cpp file.


**Step 4:**


In AVC_robot open the "makefile" with Geany. Where it says DIR = C:\\SFML by default SFML extracts to SFML-2.5.1 change C:\\SFML to C:\\SFML-2.5.1 or where you extracted SFML to e.g. DIR = C:\\Users\Stephen\Downloads\SFML-2.5.1. In the make file where it just says robot: (line 5) add the extension .exe onto the name e.g. robot.exe: . Do the same for line 6 where it also has robot with no extension.
Repeat the above step for the AVC_server "makefile".


**Step 5:**


Delete the server3.o and server3.exe from their folder (if they exist). Delete the robot.o and robot.exe from their folder (if they exist).


**Step 6:**

From where you extracted SFML-2.5.1, Copy all the .dll files from the bin folder. Paste and replace the .dll files in both AVC_server and AVC_robot folders.


**Step 7:**


Open server3.cpp from the AVC_server folder with Geany. Open the Build drop down menu from the top and then click "Set Build Commands". Where it says Independent commands. Change the Make command to “mingw32-make”. Click Ok.


**Step 8:**


With server3.cpp still open, click build and then make, or Shift + F9. Click Execute and the server program will start. Allow it through your firewall with public/private at least public access. A white program that has a loading icon as the mouse. The map will then load and wait for the robot to start.


**Step 9:**


While the server program is still running. Open robot.cpp from AVC_robot in a new Geany window. Geany will still have the custom make commands saved in its build option. All you need to do is build and then make, or Shift + F9. You then need to execute robot.cpp (F5 by default). May need to execute twice to run the program.
In our version you need to select which map mode you want (core, completion, or challenge). The robot will then start to move on its own.


**Install Instructions for Linux Using Geany:**


**Step 1:**


Go to https://sfml-dev.org/download/sfml/2.5.1/ download the Linux 64-bit version of SFML, it downloads a zipped file. Extract it to where you want it to be. For me after I extracted the SFML zip file the file location was: /home/thessmstep/ENGR101/SMFL-2.5.1


**Step 2:**


Download AVC_Linux from the Assignment 3 page and extract it to where you want it. Open up AVC_server folder located inside this file. Open the makefile with Geany. Where it says SFML = PATHFILE. Make the PATHFILE equal the location where you extracted SFML too. In this case: SFML = /home/thessmstep/ENGR101/SMFL-2.5.1 . Do the same for AVC_robot's makefile.


**Step 3:**


Download from CodingForDucks github page robot.cpp file. Place this file in the AVC_robot folder.


**Step 3a: (OPTIONAL, lets robot be duck)**


This is an optional step but lets the robot look like a duck. Download our server3.cpp and Wilson.png. Place these in the AVC_server folder.


**Step 4:**


Delete the server3.o and server3 file (if they exist). Delete the robot.o and robot file if they exist.


**Step 5:**


Open server3.cpp in Geany and make the file (build, make or just shift + F9). Now execute the file. Now open robot.cpp in a new Geany window. Make robot.cpp and then execute it also. You need to input what maze version the robot will run.

