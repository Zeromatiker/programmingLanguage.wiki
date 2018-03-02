Here is a list of predefined object types with short explanations and examples:

### @Number
Numbers like `0`, `1`, `42`, `-9000`, `0.1` con be written just like that. They are supported by all the main operators like `+`, `*`, ...

    x = 5 * 42 - 4 * 42
    y = x / 42 - 1
    z = (x-y)**2 / 42
    z == Number(42)

### @String
    str := "adsf"

### [[@Char|Char]]
    c := 'x'

### @Bool
like this: `@Bool := {true, false}` but with calculation stuff & so on. 

### [[@Array / Tupel|Array]]
    a := 1,4,9,4,1
    asdf := ("yolo","swag","gemo")

### [[@Set|Set]]
somehow like Object types

    allowedInput := {"yes","y","no","n"}
    natNums := {1..}
