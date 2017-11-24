## if
The _if `this` do `that`_ statement is written like this:

    this ?:
        do(that)
        do(that2)

    // or
    this ?: do(that)

    // e.g.
    x == 5 ?: x = 12

## else
    this ?: 
        do(that)
    !: 
        do(somethingElse)

    // or
    this ?: do(that)
    !: do(somethingElse)

    // or
    this ? do(that) !: do(somethingElse)

## assignment

    // e.g.
    x := getInput()
    isZero := x == 0 ?: 1 !: 0
    
    // order of operation
    isZero := ( (x == 0) ?: 1 !? 0 )