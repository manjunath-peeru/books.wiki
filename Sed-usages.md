# To insert line at top of the file

Example: to insert `#define const`  to every file

(GNU) sed can add that to the top of each file with something like 

`sed -i '1i#define const' *.c *.h.`
