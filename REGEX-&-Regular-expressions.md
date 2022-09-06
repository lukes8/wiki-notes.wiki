#### How to extract nickname from email - nick is based on first letters of lastname and firstname

Example: luke.peace@gmail.com >> peacluk

Lets open Notepad++ and place some list of emails.
Lets find and replace them via this regex

FIND: 
^([a-z][0,3]).*?\.([a-z][0,4]).*?\r\n

REPLACE:
$2$1\r\n

