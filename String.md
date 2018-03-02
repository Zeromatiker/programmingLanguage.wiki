### @String

Strings are [[Array]]s of [[Char]]s. They are constructed using `""`.

    newStr := "Hello, I am a string"

Strings can be concatenated by simply putting them behind each other

    someStr := "hello, "
        "42 is the answer" "and the answer is 42."
    bla := newStr ". " someStr

If you only want to concatenate string-variables you have to put an empty string in between: `someStr "" bla`, because else it would be too easy to accidentally concatenate two variables by a missing operator like `+`. Non-string variables get automatically converted to strings.