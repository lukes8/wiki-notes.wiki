### Bash script generate steps 
```
#!/bin/bash
#================================================================
# HEADER
#================================================================
#% SYNOPSIS
#+    bash-script.tutorial.sh
#%
#% DESCRIPTION
#%    This is a script to get summary about apps from git + release steps for openshift related cluster via helm Chart 
#%
#%
#% EXAMPLES
#%    ./bash-script.tutorial.sh
#%
#================================================================
#- IMPLEMENTATION
#-    version         1.0.0
#-    author          
#-
#================================================================
#  HISTORY
# 
#================================================================
# END_OF_HEADER
#================================================================

SCRIPT_NAME="$(basename ${0})"


##### PROPERTIES

root=/c/Users/Public/Documents/projects

## choose one env argument: uat/prod
env=prod
## choose one project_selected argument: project_2/project_1
project_selected=project_2		


## START 
project_2Setup() {
	title_setup="SETUP FOR project_2 PROD RELEASE"
	
	project1=$root/path-todo
	project2=$root/path-todo
	project3=$root/path-todo
	project4=$root/path-todo
	project5=$root/path-todo
	project6=$root/path-todo

	array=$project1,$project2,$project3,$project4,$project5,$project6
	# array=$project1,$project2
	ignore_deployment_title_suffix_array_choice="(todo_if_needed1|todo_if_needed2)"

	array_image_list=
	deployment_suffix=TODO
	helm_cmd_list=

	console_prod="todo"
	console_uat="todo"
	console=$console_uat

	cluster_prod="todo"
	cluster_uat="todo"
	cluster=$cluster_uat

	title_project=project_2

	## release_branch=origin/release/sprint8
	release_branch=
	
	
	dap_url_promotion_prod="todo"
	dap_url_promotion_uat="todo"
	dap_url_promotion=$dap_url_promotion_uat

	dap_url_helm_prod="todo"
	dap_url_helm_uat="todo"
	dap_url_helm=$dap_url_helm_uat
	
	artifactory_url=""
	artifactory_url_list=		
}
## END


## START 
project_1Setup() {
	title_setup="SETUP FOR project_1 PROD RELEASE"
	
	project1=$root/todo
	project2=$root/todo
	project3=$root/todo
	project4=$root/todo
	project5=$root/todo

	array=$project1,$project2,$project3,$project4,$project5
	ignore_deployment_title_suffix_array_choice="(todo_if_needed1|todo_if_needed2)"

	array_image_list=
	deployment_suffix=TODO
	helm_cmd_list=

	console_base="todo"
	console_todo="todo"
	console_todo="todo"
	console=$console_uat

	cluster_prod="todo"
	cluster_uat="todo"
	cluster=$cluster_uat

	instance_todo=todo
	instance_todo=todo
	instance_prod=prod1

	title_project=project_1

	release_branch=origin/master

	title_project_1_todo=todo
	title_project_1_todo=todo
	title_project_1_todo=todo

	title_project_1_todo=project_1-todo


	dap_url_promotion_prod="todo"
	dap_url_promotion_uat="todo"

	dap_url_promotion=$dap_url_promotion_uat

	dap_url_helm_prod="todo"
	dap_url_helm_uat="todo"
	dap_url_helm=$dap_url_helm_uat
	
	artifactory_url="todo"
	artifactory_url_list=		
		
}
## END

# Just uncomment one option what you wish to generate (project_2 or project_1)
if [ "$project_selected" = "project_2" ]; then
	aceSetup	
else
	project_1Setup
fi


#### MAIN LOGIC

printDelimiter() {
	echo ---------
}

function fail {
    printf '%s\n' "$1" >&2 ## Send message to stderr.
    exit "${2-1}" ## Return a code specified by $2, or 1 by default.
}

pattern="^(uat|prod)$"

if [[ ! "$env" =~ $pattern ]]; then
	fail "env variable must be valid!"
fi

if [ "$env" = "uat" ]; then
	console=$console_uat;
	cluster=$cluster_uat;
	dap_url_promotion=$dap_url_promotion_uat
	dap_url_helm=$dap_url_helm_uat
fi
if [ "$env" = "prod" ]; then
	console=$console_prod;
	cluster=$cluster_prod;
	dap_url_promotion=$dap_url_promotion_prod
	dap_url_helm=$dap_url_helm_prod
fi

title_setup="$title_setup \nRelease for $title_project, env: $env, console: $console, cluster: $cluster"



#### ECHO
echo -e $title_setup

read -p "Continue to see remote branches from bitbucket? (y/n)" continue_see_branches
echo $continue_see_branches

read -p "Continue to see logs and tags for (origin)? (y/n)" continue_see_tags_for_branch
echo $continue_see_tags_for_branch


variable=$array
for i in $(echo $variable | sed "s/,/ /g")
do
	        # call your procedure/other scripts here below
		title=`echo "$i" | awk -F '/' '{print $NF}'`
		echo ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
		echo $title
		echo 

		cd "$i"
		# git fetch origin

		if [ "$continue_see_branches" = "y" ]; then
			echo "To see branches [y]"
			git branch -r --sort=-committerdate | grep -in origin | head -3
		fi
		if [ "$continue_see_tags_for_branch" = "y" ]; then
			echo "To see tags for branches [y]"
			git log origin --oneline --pretty="%d" | grep -in tag | head -1
			tag=`git describe $release_branch --abbrev=0 2> null || echo TODO`
			branch=$release_branch

		 	echo Tag describe: $tag
			echo Branch Main: $branch
		fi

		printDelimiter

		tags=`git tag --sort=-creatordate --format="%(refname:strip=2) %09%09 %(creatordate:short)" | head -1`
		tag_date=`echo $tags | awk '{ print $2}'`
		tag=`echo $tags | awk '{print $1}'`
		tag=`git describe $release_branch --abbrev=0 2> null || echo TODO`
     	deployment_suffix=`git branch -r --sort=-committerdate | grep -in $release_branch$ | awk -F '/' '{print $NF}' | head -1`
		last_cmd_text=""

		if [ "$title" = "todo" ]; then
			last_cmd_text="--set environment=$env"
			title=$title_dbace_gui
		fi
		if [ "$title" = "todo" ]; then
			title=$title_dbace_eidp
			last_cmd_text="--set route.host=todo"
		fi
	
		array_image_list="$array_image_list, $title:$tag"
		title_for_deployment=$title

		if ! [[ $title =~ $ignore_deployment_title_suffix_array_choice ]]; then
		   title_for_deployment="$title-$deployment_suffix"
		fi

		
		echo $title:$tag:$tag_date

		helm_cmd="$title_for_deployment hlm-all/$title --version $tag --install --reset-values --set image.repository=docker-registry.todo --set image.tag=$tag --set springProfileActive=$env $last_cmd_text"
		helm_cmd_list="$helm_cmd_list $helm_cmd"
		helm_cmd_list="$helm_cmd_list\n\n"
		echo $helm_cmd

		cd ..
		echo 
done
	
for i in $(echo $variable | sed "s/,/ /g")
do
	    # call your procedure/other scripts here below
		title=`echo "$i" | awk -F '/' '{print $NF}'`
		cd "$i"

		tags=`git tag --sort=-creatordate --format="%(refname:strip=2) %09%09 %(creatordate:short)" | head -1`
		tag_date=`echo $tags | awk '{ print $2}'`
		tag=`echo $tags | awk '{print $1}'`
		tag=`git describe $release_branch --abbrev=0 2> null || echo TODO`
     	deployment_suffix=`git branch -r --sort=-committerdate | grep -in $release_branch | awk -F '/' '{print $NF}' | head -1`
		last_cmd_text=""
		
		artifactory_link="$artifactory_url/$title/$tag/"
		artifactory_url_list="$artifactory_url_list\n$artifactory_link"
		artifactory_url_list="$artifactory_url_list"
		# echo $artifactory_link
		
		cd ..
done


echo ------------------------------------- Release steps
echo 1. Promote images:
echo Go to $dap_url_promotion
echo And into image list enter following:
echo $array_image_list
echo
echo 2. Uninstall old release via helm command
echo Go to $dap_url_helm
echo Subcommand is always uninstall
echo "<TODO> please check openshift/deployments naming (there might be different release names)"

echo 3. Helm upgrade:
echo Go to $dap_url_helm
echo Perform following
echo Subcommand is always upgrade
echo -e $helm_cmd_list

echo 4. Binary Evidence File 
echo    Artifactory project path roots:
echo -e $artifactory_url_list
echo 

echo "Notes/Support (not included in release steps)"
echo "Note: you can use this query "
echo "git branch --contains tags/<tag>"
echo "git log  --oneline --pretty='%d' | grep -in tag | head -5"

```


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

