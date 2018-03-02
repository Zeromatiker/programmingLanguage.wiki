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


## Operators as functions
you can create (new) functions using existing operators

    add := +
    result = add(1,2) // == 3

    equals := ==
    result = equals(1,2) // false

    addLife := +42
    result = addLife(100) // == 142

    over9000 := >9000
    result = over9000(9001) // true

or use operators as functions arguments

    numbers := (0,1,2).map(+1) // (1,2,3)
