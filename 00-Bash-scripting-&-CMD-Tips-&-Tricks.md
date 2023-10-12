### How to echo text on new lines
```
echo -e "Name\nAddress\nPhone Number"

```

### Regex bash if
```
function fail {
    printf '%s\n' "$1" >&2 ## Send message to stderr.
    exit "${2-1}" ## Return a code specified by $2, or 1 by default.
}

Regex to match
if [[ ! "$env" =~ "^(green|yellow)$" ]]; then
     fail "env is not valid! Must have green or yellow "
fi
```

### Bash script, fetch git data about multiple sample apps as summary, if condition, regex, bash array, git tag
```
#!/bin/bash

root=todo
project1=$root/todo
project2=$root/todo
project3=$root/todo
project4=$root/todo
array=$project1,$project2,$project3,$project4
array_sprint_suffix=$project1,$project2
array_choice_for_sprint="(project1|project2)"
array_image_list=
env=todo


read -p "Continue to fetch origin changes from remote git? (y/n)" continue_fetch
echo $continue_fetch

variable=$array
for i in $(echo $variable | sed "s/,/ /g")
do
                    # call your procedure/other scripts here below
                               title=`echo "$i" | awk -F '/' '{print $NF}'`
                               echo ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
                               cd "$i"
                               if [ "$continue_fetch" = "y" ]; then
                    git fetch origin
                        fi
                               tags=`git tag --sort=-creatordate --format="%(refname:strip=2) %09%09 %(creatordate:short)" | head -1`
                               tag_date=`echo $tags | awk '{ print $2}'`
                               tag=`echo $tags | awk '{print $1}'`
                               if [ "$title" = "different-name-4-repo-folder" ]; then
                    title=different_name
                               fi
                               array_image_list="$array_image_list, $title:$tag"
                               title_for_sprint=$title

                               if [[ $title =~ $array_choice_for_sprint ]]; then
                                  title_for_sprint="$title-sprint<TODO>"
                               fi

                               echo $title:$tag:$tag_date

                               git branch -r | grep -in release
                               echo "helm upgrade $title_for_sprint hlm-all/$title --version 1.2 --set image.tag=12345 --set profileActive=$env"

                               cd ..
                               echo 
                done

```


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

### How to remove folder quickly via cmd
```
@ECHO OFF
ECHO Delete Folder: %CD%?
PAUSE
SET FOLDER=%CD%
CD /
DEL /F/Q/S "%FOLDER%" > NUL
RMDIR /Q/S "%FOLDER%"
EXIT
```
or 
```
@ECHO OFF
SET FOLDER=%CD%\%1
ECHO Delete Folder: %FOLDER%?
PAUSE

CD /
DEL /F/Q/S "%FOLDER%" > NUL
RMDIR /Q/S "%FOLDER%"

echo Completed
pause 5

EXIT
```
you can use this script. Call just like this 
```
$name_script.cmd <file_name_to_be_deleted>
```

Resource: https://pureinfotech.com/delete-large-folder-fast-windows-10/

