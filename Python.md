## Syntax and Semantics
Functions are defined using the dif function. Functions do no define return datatypes, or whether anything is returned.
Pythons equivalence of null is None.
Variables and types do not have to be declared.
Indentation is crucial for delimiting. Python is quite lax in type declaration, but as opposed to other languages is quite strict in its use of indenting white spaces. Indenting inwards is used to show that a block of code belongs to function or a loop.
Python does not require a semicolon at the end of statements but loop and function definitions requires a colon.


## Data Structures and Libraries
A module is a chunk of code that's functions, classes or attributes can be accessed after being imported.
Python supports the common types such as Booleans, Numbers, Strings, Bytes, Lists, Tuples, Sets and Dictionaries.
Lists are similar to arrays in Java. Elements in lists can indexed in intervals- using a method called slicing. For searching lists index() finds the first occurrence postion and count() is similar to Java's length(). Del statement can be used to delete specific items.
The csv module can be imported to interact with csv files. 
Python's dictionaries make using key value pairs quite simple.
Lists containing lists should be deep copied to avoid the initial list from being changed.
Common data structures are lists and dictionaries, and tuples are also used though they are immutable.



## Supported Paradigms
Python is a functional language. Functions can be created to have optional arguments, by setting default values.
Python is object oriented- everything can have attributes and methods. Functions are objects.
Some operators will coerce integers to floating point numbers. You can coerce using int() and float().
Python supports list comprehension. Using list comprehension it s possible yo map a function to elements in a list.
In this assignment we looked at using main() and if name==main. This is helpful to know. Lets say file A has code under the main and not under main. Using
if name==main allows code both under main and not under main to run. If you import A into a file B only code not under main will work.
Pytest is a unit testing framework that can be download using pip. The test function must start with the name 'test'. Using the assert command we are able to set an expected value of the output. The tests can be run from VSCode.
List comprehension allows us to create a new list using values from an old one. Dist comprehension allows to iterate through dictionary structures. We can use this to make new lists.


## Under the Hood
Python applications can be run from the command line using the Python tag before the name of the python file.
In addition to installing Python, a Python interpreter must also be downloaded.
A Python application can be run from an IDE with the correct plugin, the command window, or from the REPL.
Python is an interpreted language. Code is first interpreted, then compiled.
Pythons dynamic typing makes it slower, as more resources are used.
