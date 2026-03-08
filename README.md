# StringScript

StringScript is a minimal programming language that simplifies the complexity and removes the feature bloat of many modern programming languages.

## Hello World
```
lets write 'hello world!'
> hello world!
```
Unlike other programming languages that use `print`, we use `write` because we don't normally use printers. Also, there's no need for parentheses around the string which may confuse beginners. The `lets` at the beginning signifies excitement.

## Variables
Like other programming languages, we also have variables. The variable declaration syntax doesn't use equal sign, simplifying your code a lot.
```
a 'hello world!'
lets write a
> hello world!
```
This language also doesn't have variable not declared error, so you can sleep well knowing that your program will always run. All variables are empty by default.
```
lets write a_non_existent_variable
>
```

## Arithmetic
This language doesn't use standard arithmetic symbols like `+`, `-`, `*`, or `/`. Instead, we use keywords to do all the heavy lifting. This is good because keywords look like variables, enforcing consistency.
For example, you can use `cat` to concatenate two strings.
```
ab cat 'a' 'b'
hello 'hello'
space ' '
world 'world'
hello_world cat cat hello space world
lets write ab
lets write hello_world
> ab
> hello world
```

There are also other keywords, here is a comprehensive list of all of them:
* `cat x y`: concatenate two strings
* `rev x`: reverse a string
* `peek x`: take the first character of `x`
* `pref x y`: take the prefix of `x` up to and including the first occurence of `y` or take the entire string if there's no occurence of `y`
* `trunc x y`: limit the length of `x` up to the length of `y`
* `inter x y`: intersection of two strings
* `exec x`: execute a given string as a program
* `write x`: print to standard output and return its argument
* `read`: read from standard input
* `quote`: a single quote `'`
* `shuffle x`: shuffle `x`, what do you expect?

## Parsing
The interpreter treats the entire program as a long stream of tokens. So, something like this
```
lets write 'meow'
a cat 'saying '
lets write 'meow'
```
is turned into this
```
lets write 'meow' a cat 'saying ' lets write 'meow'
```

The parser ensures that all possible programs are valid. In fact, you can also do something like this which is perfectly valid
```
cat 'meow'
```

So now, this program means completely different thing
```
a cat 'is' 'meowing'
lets write a
> meow
```

Also, there's no such thing as syntax errors. All missing arguments will be filled by empty strings.
```
lets write
>
```

And technically `lets` isn't special, it's just a sacrificial variable so that you don't redefine `write` or other keywords.

## What about numbers?
There is no number, boolean, array, or pointers. This language is all about strings. In fact, you can do this
```
five 5
lets write five
>
```
Why is it empty? Well, `5` is the name of a variable.

```
10 "ten"
lets write 10
> ten
```

You can even use symbols as identifiers
```
+ "plus"
```

or redefine strings
```
'hi' 'hello'
lets write 'hi'
> hello
```

And of course, don't confuse `"` and `'`.
```
say "hello"
lets write say
>
```
This outputs empty because `"hello"` is treated like `" hello "`, where the two `"`s are variables.

## Branching
There's no `if` statement.

## Looping
There's no `for` or `while` statement.

## Function
Never heard of that.

## WTF?
Wait, so how are we supposed to do anything useful?

