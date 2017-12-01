somehow like Object types, can be used to create new objects with certain properties

    newSet := {0..42}
    newSet2 := {"asdf", "fdsa"}
    newSet3 := {x | x > 42}
    newSet4 := Set(1,2,3,4,5,6)
    newSet5 := {x | x @= newSet4 && x%2 == 0}