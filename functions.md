## input tuple
functions are declared using a tuple/array and a part containing the things to calculate.

`add :=` **a, b**`: a+b`

is the same as:
`add :=` **(a, b)**`: a+b`

## named declaration
By default they are anonymous but can be used to declare a variable, which renders them named.

**add :=** `a, b: a+b`

## return
The return point of a function is indicated by `=>` for named functions and `->` for anonymous ones, it returns the result of the operation in that line. The `->` return type can be stacked like `-->` or `----->` to return out of higher order functions (or loops).
Single line functions return the result of the operation automatically.


    f := x, y:
        a := x**2 + y**2
        => Math.sqrt(a)


    f2 := x: x**2

A function is invoked like everywhere else.

    f(a, b)


## Alternative forms
options that may be replace the current idea

    f := (a, b){
        do("something", a, b)
        => "asdf"
    }
    f2 := (x){x**2}

or

    f := a, b =>
        do("something", a, b)
        => "asdf"
    
    f := x => x**2