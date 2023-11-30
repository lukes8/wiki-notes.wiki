### CET
```
CET - central european time
https://time.is/cs/UTC
UTC - universal coordinated time (base is London)
```

### How to make a printscreen on WIN
```
win + shift + S - you can also start drawing on the image you opened
```


#### How to edit text on multi lines, how to place multi cursors on specific positions
###### Notepad++
```
Settings - Preferences - Editing - Enable Ctrl + Mouse click multi selection
Hold CTRL, select places where you want to enter text, release CTRL and start typing

or
Hold SHIFT + ALT + arrows, this simply place your cursor up or down lines and start typing
```


#### How to extract nickname from email - nick is based on first letters of lastname and firstname

Example: luke.peace@gmail.com >> peacluk

Lets open Notepad++ and place some list of emails.
Lets find and replace them via this regex

```
luke.peace@gmail.com

FIND: 
^([a-z][0,3]).*?\.([a-z][0,4]).*?\r\n

REPLACE:
$2$1\r\n

RESULT:
peaceluk  ..here the second regex says..take everything up to 4 letters

OR

luke.pe@gmail.com

FIND: 
^([a-z][0,3]).*?\.([a-z][3,4]).*?\r\n

REPLACE:
$2$1\r\n

RESULT:
nothing because the second regular expr says..take only two options..lastname with 3 or 4 digits

```