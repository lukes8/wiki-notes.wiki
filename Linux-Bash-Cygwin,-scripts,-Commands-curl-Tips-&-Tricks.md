### .htaccess file for php apache server, How to enable https and redirect our sites to https 
```
Example for google.com

RewriteEngine on
RewriteCond %{HTTP:X-Forwarded-Proto} !https
RewriteCond %{HTTP_USER_AGENT} !(BlackBerry)
RewriteCond %{HTTP_USER_AGENT} !(Windows\sNT\s5\.[12])
RewriteCond %{HTTP_HOST} ^(www\.)?google.com
RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [L]

```

### Some curl commands, how to send file via curl, how to get zip file etc.
```
curl -u username:password http://example.com


$ curl -F file=@<file.mdb> <url>

Get file and write it to file system
$ curl <url> -O -J -L
```


### How to search for last command, history -w, history -c
```
just press CTRL+R and type any letters, with this you can see history commands starting with typed letters

This shows you list of last commands
$ history

Sometimes the commands are not saved into history after you close session, here is fix how to write last commands from cache to history file
Tip: Commands are saved into file ~/.bash_history so you can also adjust it
$ ./gradlew bootRun
$ history -w
$ exit

open new session or cygwin, now you should be capable to see your last above commands
$ history

To clean up history
$ history -c
```


### Script to search for some text in EAR/WAR package files via unzip without extracting the file
Tip: when you need to check something in more packages but dont want to open it

Here we can see that log4j occurence will be searched for in nested WAR package 

```
#!/bin/sh

#set path='$1'

basepath=`pwd`			# current path + .zip temporary folder
filename='*.ear'		# search for all *.ears files in current folder

for file in $filename
do
	path=$basepath/${file}_zip
	cd $basepath
	mkdir $path
	echo $file && unzip $file -d $path >&-;

	cd $path && for file in `find . -maxdepth 1 -iname '*.war'`; do unzip -l $file | grep -i log4j; done
	
	rm -r $path
	echo Deleted temporary zip folder for $file...
	echo ------------------------

done

echo Completed checks...

#mkdir $path
#for file in $filename; do echo $file;unzip $file -d $path >&-;done && cd $path && for file in `find . -maxdepth 2 -iname '*.war'`; do unzip -l $file | grep -i log4j; done

#rm -r $path

```



