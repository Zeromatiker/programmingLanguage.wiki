## declaring
### variable (constant)
    a := 123

### variable (writable)
    #a := 123
    // syntax isn't very good; # could be used for e.g. pointers

## changing
    a = 321

## domain
    a{0..1000} := 123
    b{"asdf", "yolo"} = "yolo"
    // syntax isn't good; Symbol like ∈ is needed: b∈{0,1}; b ∈ int ...