## Getting Started (Work in Progress)

Desmond, being a Lisp, is quite an easy language to learn, as the syntax is extremely simple. This is due to the fact that language structure and data are treated as if they are the same thing.

Start up a REPL (Read, Eval, Print, Loop) to follow a long.

```bash
$ php repl.php
```

Once you've got a REPL fired up, you can write the following code examples into it to get their output.

### Numbers
Desmond is capable of recognizing both whole and decimal numbers.

```clojure
7
```

```clojure
4.20
```

### Strings
Strings are a series of characters surrounded by double quotes. Anything between those quotes will be recognized as one piece of data.

```clojure
"This is a piece of textual data."
```

If you wish to have a string that contains a double quote, you'll need to escape it with a backslash.

```clojure
"This is a string with a \"double quotes\". "
```

### Symbols
Symbols are pieces of data that are most often used as placeholders for something else. Much like in math, where you can write `X = 7`, and then refer to `X` as if it is `7`. We'll get into defining symbols later, but for now you can try writing one into the REPL.

```clojure
my-symbol
```

You can see that it evaluates to itself if it has not been assigned another value.

Symbols can also contain special characters to help express their meaning.
- `my-symbol`
- `:my-symbol`
- `my_symbol`
- `mySymbol!`
- `my-symbol?`

You'll often see symbols prefixed with a colon (`:`) under certain circumstances. Usually when used as a function argument or Hash key. More on those things later.

### True, False and Nil
True and False are basically what they sound like. They are boolean values that are most often used to decide if some condition is true or false. A real life example would be if you were to ask a friend if a cow is an animate object. They would reply `true`. Whereas if you asked if a hammer was an animate object, they'd say `false` (unless they're stupid.)

```clojure
true
```
```clojure
false
```

Nil is a bit more vague, because it literally means "nothing." It is used to describe something that has no value.

```clojure
nil
```

### Vectors
A vector is a fancy name for an collection of stuff. The stuff being other Desmond data types, possibly including more vectors. They are defined by using opening and closing square brackets.

Here's an example of an empty vector.
```clojure
[]
```

And one with a few numbers in it.
```clojure
[1 2 3]
```

And another with a bunch of random types.
```clojure
[my-symbol 2 "three" nil]
```

### Hash
A hash is another collection of data, much like a vector, with one key difference. Hashes are pairs of keys to values. That is a Hash must contain an even number of arguments, where every odd value refers to the next even value.

Empty hash.
```clojure
{}
```

Hash with one key=>value
```clojure
{:name "Desmond"}
```

!TODO Implement a function to retrieve a value, or this is useless.

### Functions
LISP, and by extension, Desmond, are functional languages. That means the functions are "first class citizens" so to speak, and are treated as any other piece of data. Although they are different from other data types, because instead of holding information, they are executable. Meaning they hold instruction code, which can be run at a later date. But since they're treated as just another data type, you can pass them around your program and execute them if, when and where you choose. This will make more sense later.