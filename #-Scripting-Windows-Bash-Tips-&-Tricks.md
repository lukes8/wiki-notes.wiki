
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

### How to copy folder structure without copying files, in silent mode, with level depth
Copy only empty folder structure
```
robocopy 'source' 'destination' /e /xf *
```

Copy max 5 folders in depth level
```
robocopy 'source' 'destination' /e /lev:5 /xf * 
```

Copy in silent mode, not log any info to output
```
robocopy 'source' 'destination' /e /lev:5 /NFL /NDL /NJH /NJS /nc /ns /np /xf *
```