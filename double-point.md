## `..` 
is used to create an array usually containing numbers (natural - real numbers).

`1..10` creates the array: (1,2,3,4,5,6,7,8,9,10)

### Syntax
`a,b..c`
* `a` is a number which defines the starting point.
* `b` is a number > `a` which defines the step size (=b-a). If it is omitted the step size is 1.
* `c` is a number > b > a which defines the end of the list. Every number in the array is <= `c` 

### one side open
It can be used with one side open, to create an infinite array: `0..`, `..-100`

Take care when looping over infinite arrays: maybe there is no point to begin or to end the loop. Errors may be the result.

### create [[set|Set]]
you can use arrays created by `..` to make sets, e.g.: `{0..9}`, `{1..}` or `{-100,-90..100}`