In this wiki page I will explain the intricacies of Javascript. 

# Syntax & Semantics
Javascript requires a semicolon at the end of every command. The common standard output for Javascript is console.log.
Similarly to Python, variables are not typed. Variables can be declared using 4 different methods. 

1) The first way is to use _let_. Using _let_ allows you to temporarily provide a different value to the variable, when in a different scope than where it is defined. A variable defined using _let_ does not allow you to redefine the value when in the same scope it is defined.
2)The second way is to use _var_. Using var allows for the value to be changed anywhere in the code.
3)The third way is to use _const_. A variable can be defined as an unchangeable constant using _const_.
4)The fourth way is to to not use a defining key words and to just assign a value to the variable.
[Variable Resources](https://www.w3schools.com/js/js_variables.asp)

Javascript supports both the use of functions and methods.
Javascript functions are defined using the function keyword followed by the function name, and a bracket with parameters if required.
![image](https://user-images.githubusercontent.com/76875002/216785486-0f0f3744-595f-4cd0-9208-1a98e25c8327.png)
[Functions Resource](https://www.w3schools.com/js/js_functions.asp)



# Supported Paradigms
Javascript supports the object oriented paradigm using classes.
Classes can created using the class keyword. Classes can have properties or values that are specifically connected to the object. Object properties can be accessed in the class using the _this_ keyword. Properties can be added to a class using the constructor function. Javascript's object oriented paradigm supports inheritance from parent objects. This can be done using the extends keyword to extend from the parent class, and using the super operator which passes parameters to the parent.

Methods are similar to functions but do not require the function keyword, and they belong to objects and classes. Methods that return a property require the get keyword, while methods that change a properties value require the set keyword.
[Method Resource](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions)


# Data structures and Libraries

#Under the hood
JavaScript can be considered a scripting language. A scripting language like JavaScript is interpreted and it interacts with an existing system, this instance being web browsers.
[ScriptingResource](https://www.techtarget.com/whatis/definition/scripting-language#:~:text=A%20scripting%20language%20is%20a,as%20C%20and%20C%2B%2B.)

Every internet browser has its own JavaScript engine. It is interpreted at runtime by internet browsers- which means it is translated into a byte form the executing machine can understand. After a JavaScript engine scans script files, it creates an environment called the Execution Context which handles the code execution. During the context runtime, a parser goes through the source code and allocates memory for the variables and functions. Within the Execution Context there are global execution contexts and function execution contexts which are called by the call stack. It is the global execution context on the stack that calls  the function execution context on top of the stack.

A JavaScript execution context has two phases- a creation and execution phase. In the creation phase the engine creates the execution context, sets up the environment and variables and sets up the chain of executions. In the execution phase a browser's engine executes the code line by line- where variables are assigned and changed in memory, and new execution contexts are made when functions are called.
[JavaScript Execution Resource](https://www.freecodecamp.org/news/how-javascript-works-behind-the-scene-javascript-execution-context/)

Primitive data like strings,numbers, and booleans, and references are stored on the stack. Primitive data types have a fixed size. The size of the stack is fixed, but varies by browser. JavaScript uses the heap for dynamic memory allocation to store objects and functions. Items stored on the heap have no size limit as more space will be allocated  when needed.
[Memory Resource](https://felixgerschau.com/javascript-memory-management/)

To manage and maintain memory, JavaScript uses automatic memory management known as garbage collection.  A garbage collector monitors memory allocation and decides when stored memory is no longer needed and can be cleared. Garbage collecting is accomplished using different techniques like reference counting/monitoring which sees whether a stored item is referenced again or the industry standard mark and sweep algorithm which implements reference counting more effectively by mapping objects on a relational tree to find references.
[Memory Management Resource](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

Unlike C, JavaScript does not allow for direct memory access like memory allocation or clearing, as memory management is automated.

JavaScript can interface with other languages through the use of cross compilers which allow you to convert languages to run on JavaScript's engine.
[Interfacing Resource](https://techbeacon.com/app-dev-testing/javascript-vs-other-languages-live-long-prosper#:~:text=Both%20Java%20and%20JavaScript%20support,Java%27s%20JVM%20or%20JavaScript%20engines.)

It is possible for JavaScript to interact with hardware. The first way is to write code in JavaScript and to use an API that makes the the hardware act as the API's client. Another newer way is to run JavaScript directly on an embedded system, though not all embedded systems are capable of this. Another option is to run JavaScript on a single-board computer, which in turn is capable of running Linux which in turn is capable of running Node.
[JavaScript Hardware Resource](https://livebook.manning.com/book/javascript-on-things/chapter-1/89)



## What is Javascript good for, and why. 
JavaScript is only language that allows you to manipulate the DOM.



# Resources

