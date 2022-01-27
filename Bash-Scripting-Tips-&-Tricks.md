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



