##### Step 1
Create OTFport.bat in editor mission folder with the following content:
```
@set var=_v086

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.bornholm\"
del "./TvT_OnTheFly%var%.bornholm\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Woodland_ACR\"
del "./TvT_OnTheFly%var%.Woodland_ACR\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Sara\"
del "./TvT_OnTheFly%var%.Sara\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Sara_dbe1\"
del "./TvT_OnTheFly%var%.Sara_dbe1\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.takistan\"
del "./TvT_OnTheFly%var%.takistan\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Zargabad\"
del "./TvT_OnTheFly%var%.Zargabad\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Stratis\"
del "./TvT_OnTheFly%var%.Stratis\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Chernarus_Summer\"
del "./TvT_OnTheFly%var%.Chernarus_Summer\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Panthera3\"
del "./TvT_OnTheFly%var%.Panthera3\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.IsolaDiCapraia\"
del "./TvT_OnTheFly%var%.IsolaDiCapraia\.*"

xcopy /y /e /c "./TvT_OnTheFly.Desert_E" "./TvT_OnTheFly%var%.Altis\"
del "./TvT_OnTheFly%var%.Altis\.*"

pause
```

##### Step 2
Change first line `@set var=_v086` to another number to change map version.

##### Step 3
Execute bat-File and see the magic. You may close the window after completion (it will pause at the end).

##### Step 4
Mark all created mission directories, right click, "createPBO" (you will need cPBO for this). Upload your map in TS Missions-Bastelstube