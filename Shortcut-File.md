- in .vbs
```batch
   SetWshShell = CreateObject("WScript.Shell")
   WshShell.Run chr(34) & "myfilename.bat" & Chr(34), 0 
   Set WshShell = Nothing
```
- in myfilename.bat
```batch
   \\10.55.10.220\foldername\myfilename.lnk
```