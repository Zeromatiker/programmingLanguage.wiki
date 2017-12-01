## new instance
to create a new instace of an object (=variable) use:

    newNumber := @Number(42)  // same as newNumber := 42
    newNatNum := @Number.N(42)  // an only be in the range 1..
    newObj := @Object(arg1, arg2)
    #newPerson := @Person("some name", 30, "some address")
    newPerson = @Person("new name", 31, "new address")

to predefine the type of the new object, before it gets any value assigned, use:

    someNatNum@Number.N = 123


## access and change values
use a '.' to assess the values of an object(-instance):

    currentName := newPerson.name

changing them works the same way:

    newPerson.name = "Bob"
    newPerson2.age = 42

to change multiple values at once you can use:
    
    newPerson.
        name = "Alice"
        age = 20
        home = "Wonderland"


## creating new Object templates / classes

    @Person.
        prototype := Object
        type := @String("Person") // := "Person" would have been the same, but shorter
        #name := "default name" 
        #age@Int    // standard value for Int is 0, so the := 0 can be omitted
        #home@String
        (name, age, home): // constructor
            ~name = name
            ~age = age
            ~home = home
        toString = ():
            ~name + ", age: " + ~age + ", lives in " + ~home
    