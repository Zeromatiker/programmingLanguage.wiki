## only constant global vars
this prevents functions from having different results because of changing global vars. This affects all types of vars/objects (numbers/functions/...).


## `.` at the start for `this.`
    someObj
        .someAttr = 123
        .x = 42
        .f = (x): .x**x


## concatenation by space
A space between two objects/vars/strings/numbers/... calls the concatenation operator
    
    a := "asdf" "fdsa" // == "asdffdsa"
    b := "1: " 42 ", 2: " (1,2,3) ", end" // == "1: 42, 2: (1,2,3), end"
    c := 123 456 // == 12356


## Object type char
use single quote to create

    c := '1' // == @char('1')
    str := 'a' 'b' 'c'
    cArr := '1', '2', '3'
