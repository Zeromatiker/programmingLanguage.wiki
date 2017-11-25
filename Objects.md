## new instance
to create a new instace of an object (=variable) use:

    newNumber := Number(42)
    newObj := Object(arg1, arg2)
    #newPerson@Person := Person("some name", 30, "some address")
    newPerson = Person("new name", 31, "new address")

## access and change values
assess values of object (-instances) using a `.`:

    // e.g.
    currentName := newPerson.name

changing them work the same way:

    // e.g.
    newPerson.name = "Bob"
    newPerson2.age = 42

to change multiple values at once you can use:
    
    // e.g.
    newPerson.
        name = "Alice"
        age = 20
        home = "Wonderland"


## creating new Object templates / classes
the first letter of the name has to be UPPER CASE

    // e.g.
    Person.
        prototype := Object
        type := "Person"
        #name@String := "default name" 
        #age@Int    // standard value for Int is 0, so the := 0 can be omitted
        #home@String
        (name, age, home):
            ~name = name
            ~age = age
            ~home = home
        toString = ():
            ~name + ", age: " + ~age + ", lives in " + ~home
    