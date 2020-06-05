Installing SFML:

Trial and error. Found that avc_server and avc_robot had everything you needed to run the thing AAAAAAAHHHHH.

So long as we have the SFML downloaded from website for our bit verson and geany and mingw we are fine. Don't need to copy SFML **dll** files to folder. Just ensure that SFML is in C: else need to change make file DIR to that location.


**REASONS WHY SERVER3.CPP DID NOT WORK:**

When launching the server3.cpp from geany it would run but then when ctr + c in terminal window. The server3.exe would disappear. Turns out the antivirus I have installed was auto-quarantining the server3.exe file. This lead to geany being unable to create a new file with the same name. I solved this by going into my antivirus and restoring and adding an exception for server3.exe. This is the only file that my antivirus was quarantining. I am going to say that it was because server3 required port/ip/something to do with networking and my antivirus was not too happy with this.