## `..` 
is used to create an array containing numbers (integers).

`1..10` creates the array: (1,2,3,4,5,6,7,8,9,10)

### one side open
It can be used with one side open, to create an infinite array: `0..`, `..-100`

Take care when looping over infinite arrays: maybe there is no point to begin or to end the loop. Errors may be the result.

### create [[set|Set]]
you can use arrays created by `..` to make sets, e.g.: `{0..9}` or `{1..}`