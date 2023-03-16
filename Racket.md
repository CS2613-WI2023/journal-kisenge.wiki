What's all the racket about Racket? I am not sure but lets see. 

# Syntax

Racket is the descendant of Scheme which is a descendant of Lisp. Lisp is a language designed for easy manipulation of data strings, which is why Racket has a heavy focus on list manipulations and list interactions.
[Syntax Resource 1](https://beautifulracket.com/appendix/why-racket-why-lisp.html)

Lists are enclosed in parentheses, operations are enclosed in parentheses and scopes are determined using parentheses. The > symbol is used to evaluate expressions.

To set values the 'define' keyword can be used- like so. This is the equivalent of creating  a variable. To have more control of a 'definition's'/variable value, then the let keyword can be used to set a value in a specific scope.

![image](https://user-images.githubusercontent.com/76875002/221961233-6f72751c-80a7-4b0f-bd22-0bf080a63deb.png)

Functions/procedures are defined like so- by providing the function name and parameters. They aremainly referred to as procedures in Racket but I will refer to them as functions to have continuity between wikis.
![image](https://user-images.githubusercontent.com/76875002/221961914-b9a80d3b-6702-479f-b904-cd7c73c6ed94.png)

Functions can also be nested-
![image](https://user-images.githubusercontent.com/76875002/221963404-af75bad9-15f1-4bb2-9922-04da651f1987.png)

A function can also be passed a function. 
![image](https://user-images.githubusercontent.com/76875002/221970678-4526a309-7afa-40e3-8aad-aed6ba09649d.png)

Operations occur using a  (f param1 param2) format.
Ex: 
(+ 1 1)  ; => 2
(remainder 5 2) ; => 1

Racket supports recursion by declaring the base case and the operations to complete before another recursion occurs. Helpful keywords like first and rest can be used to select items from the list being recursed on. Here is a simple example.
![image](https://user-images.githubusercontent.com/76875002/225731644-a1126f0a-e71b-4656-a90e-d3910e965829.png)


While loops can be achieved using recursion.
![image](https://user-images.githubusercontent.com/76875002/225716666-c05cffdb-9ed9-4e2a-b7ea-2e40b21074b8.png)

Lambda expressions act as anonymous functions to pass a value to a predetermined function. They are especially useful when going through a list to map or filter elements to a desired function.

 


# Data Structures and Libraries 

Lisp supports common various number formats like integers, binary, hexadecimal and more. Strings are also supported 

Lists can be created by putting data in brackets, and lists can be nested in lists.
Example: (1 2 3 ("a" "b" "c" (4 5 6)))

To use shapes, the #lang slideshow needs to be added into the Racket definition lang. Other modules/libraries can be accessed by #lang 'moduleName'. Additional modules can be imported by using the require keyword. There are a large number of libraries available, mainly for research and computation purposes, as opposed to visual design or for front end work. Racket is mainly used in the research environment.

The default library contains many functions/definitions that are useful for working with lists, which saves a lot of time and effort.

Racket supports a few data structures that are mainly differentiations of lists:
pairs, lists, vectors, association list, vectors and the less limited structure type.

[Data Structures Resource 1](https://beautifulracket.com/explainer/data-structures.html)

 


# Supported Paradigms

Racket is mainly and foremost a functional programming language. It means that Racket is designed so that functions are self-contained.Functional programming avoids the concept of shared mutable data. Rather than relying on state, everything a function needs is passed as input-lists aren't mutated, functions return a new list every operation. Functional programming allows for expressions to be freely combined and wrapped because each is self contained.
[Supported Paradigms Resource 1](https://beautifulracket.com/funstacker/)

Racket expressions execute in the order they are set. so Racket may also be considered procedural.

Though it is not a big focus Racket does also support Object Oriented Programming. They werent used in the assignment, but classes can be created and used.
[Supported Paradigms Resource 2](https://docs.racket-lang.org/guide/classes.html)

Racket is an imperative language as you tell the compiler what you want to happen- step by step. Though Racket has types and the ability to check types, types are not declared when values are defined. This means that Racket dynamically types values for developers. Racket sees things as values or lists. Since Racket creates a new list for every operation, Racket passes data by value.

At a main/functional focus Racket doesn't support inheritance as functions are self contained. Though inheritance is supported if you are using Racket in a object oriented fashion using classes.
[Supported Paradigms Resource 3](https://docs.racket-lang.org/reference/createclass.html#%28part._classinherit%29)



# Under the Hood

Racket is a programming Language, as it is compiled before it is run. Racket programs and expressions are compiled automatically and on-the-fly. 
Racket has the default CS compiler mode and an older BC (bytecode) mode. CS typically performs best as it creates machine code specific to the operating system and architecture.
[Under the Hood Resource 1](https://docs.racket-lang.org/reference/compiler.html)

Racket is not currently used to interface with hardware nor is being used in embedded systems.

In Racket memory is not directly accessed. Instead Racket uses a garbage collector for memory management.
[Under the Hood Resource 2](https://docs.racket-lang.org/reference/garbagecollection.html)

Racket interacts reasonably well with other languages. Racket has a C API which allows you to embed Racket code into a C program. There is a RacketScript experimental library which enables plain JavaScript to be used in Racket. As well, a library exists to write Java into Racket.
[Under the Hood Resource 3](https://docs.racket-lang.org/inside/index.html)
[Under the Hood Resource 4](https://docs.racket-lang.org/racketscript/rs-js-ffi.html)
[Under the Hood Resource 5](https://docs.racket-lang.org/profj/#%28part._.Professor.J_.Languages_for_.Racket_.Modules%29)



# Benefits and drawbacks

Though not used in the assignment one of Rackets strongest features are macros- which allow you to define patterns that modify/extend code/functions into new code. This in combination with other facilities allows for extension of the language, and why Racket is so popular for creating new "languages" or versions of languages. Language creation is one of the things Racket is used for.
[Racket Benefits+Drawbacks Resource 1](https://docs.racket-lang.org/guide/languages.html)
[Racket Benefits+Drawbacks Resource 2](https://beautifulracket.com/appendix/why-racket-why-lisp.html)


Some of Rackets other main benefits is its concision and speed. It is also strongly suited for working with data lists. While in Java the Hello World code would look like this-

![image](https://user-images.githubusercontent.com/76875002/225682878-c5f5642a-f9c1-43d7-b353-e36e0fb5c8b5.png)

A Hello World program could be executed simply like this:
> "Hello world"

Racket requires quite less code for some tasks.

Racket also has some drawbacks as well. There are approximately 12,000 Racket projects on Github, compared to approximately 7.5 million JavaScript projects. There are fewer resources available to learn how to implement tasks in certain ways and to generally have your questions answered. Though Racket does have wonderful documentation it is not always the simplest to understand as the core users and contributors to Racket are computer-science professors and researchers(Racket Benefits+Drawbacks Resource 2).

[Racket Benefits+Drawbacks Resource 2](https://beautifulracket.com/appendix/why-racket-why-lisp.html)

Personally, though Racket is faster in certain situations, it can take longer and is less straightforward to implement certain tasks, like while and for loops. Also since everything is enclosed in parentheses it can take extra time trying to align parentheses and determining where they end,  which can be annoying.


