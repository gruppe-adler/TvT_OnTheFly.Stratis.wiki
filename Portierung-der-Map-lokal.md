##### Step 1
*bat-Datei erstellen*
(Im Verzeichnis der Editor-Missionen)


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
`@set var=_v086` ändern, um Version zu setzen

##### Step 3
Bat ausführen und MAGIC bewundern. Script pausiert am Ende und kann geschlossen werden.

##### Step 4
Alle portierten Missionsordner markieren, rechtsklick "createPBO", PBOs uploaden