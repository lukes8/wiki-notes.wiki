
### When you want to copy big files such as node_modules, you can take this piece of code as a script and let's run it via cmd in Windows.
```
@echo off
set app_name=-------------BACKUP_APP-------------------

echo %app_name% START

set dest=path-to-destination-folder
set source=path-to-big-source-folder
robocopy %source% %dest% /e /mir /np /z /mt /log+:backup-log.txt


echo %app_name% END
pause
```