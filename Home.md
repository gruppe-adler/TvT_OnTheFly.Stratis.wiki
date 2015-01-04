####Quickly port the map

If you want to port the changes on OTF quickly to all available maps 

##### Step 1
Make sure the map is supported in `mission_setup/adjustInitialSpawnPosition.sqf`

##### Step 2
Change first line in OTFport.bat `@set var=_v103` to the correct number to define map version.

##### Step 3
Execute bat-File and see the magic. You may close the window after completion (it will pause at the end).

##### Step 4
Mark all created mission directories, right click, "createPBO" (you will need cPBO for this). Upload your map in TS Missions-Bastelstube. cPBO doesnt allow selecting more than 15? directories at once for whatever reason.