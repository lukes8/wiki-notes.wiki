### grep command, regex
```
In the example below, we are searching for all occurrences of the words fatal, error, and critical 
grep 'fatal\|error\|critical' /var/log/nginx/error.log

If you use the extended regular expression, then the operator | should not be escaped, as shown below:

grep -E 'fatal|error|critical' /var/log/nginx/error.log
```

### How to move line up or down
```
:m +2
:m -20 
```

### How to copy, paste lines
```
yy ... copy whole line (just like dd delete whole line)
p ... paste line under cursor
P ... paste line above cursor
```

### How to display number of rows
```
:set number
```

### How to go back/forward to last cursor position
```
ctrl + O ... back
ctrl + I ... forward
```

### How to undo or redo changes
```
:u 
:u2 ... to undo 2 changes
:redo or CTRL + R ... to redo changes
:undolist ... list of last changes
```


### How to quickly quick work (with saving for future) and return back
```
ctrl + Z ... this close the terminal in sleeping mode and you can return to your last work with fg (foreground)
fg
```

## How to search for text with ignoring case sensitive

```
less some-text
to ignore case in searches and in patterns
enter -I 

to ignore case in searches
enter -i 

```