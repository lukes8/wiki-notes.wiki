### How to get nick from an email

IN
luke.peace@gmail.com

FORMULA
=CONCAT(MID(A1, FIND(".", A1)+1, 4), LEFT(A1, 3))

OUT
peacluk

### How to get unique list from multiple columns

IN
a   a
b   f
c   d
c   a

FORMULA
=UNIQUE(INDEX(A1:B4,MOD(SEQUENCE(COUNTA(A1:B4))-1, 4)+1,ROUNDUP(SEQUENCE(COUNTA(A1:B4))/4, 0))) 

OUT
a
b
c
d
f

### How to compare two columns and get only matches values from first column
IN
a  a
b  c
c  h
d  g
n  d

FORMULA
=IF(ISERROR(MATCH(A1,$B$1:$B$5,0)), "", K4)

it will match A1 cell with second B column, you can simply copy paste the formula to whole A column

OUT
a
c
d


