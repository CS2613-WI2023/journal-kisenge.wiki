In this wiki page I will explain the intricacies of Javascript. 




# Syntax & Semantics
Javascript requires a semicolon at the end of every command. The common standard output for Javascript is console.log.
Similarly to Python, variables are not typed. Variables can be declared using 4 different methods. 

1) The first way is to use _let_. Using _let_ allows you to temporarily provide a different value to the variable, when in a different scope than where it is defined. A variable defined using _let_ does not allow you to redefine the value when in the same scope it is defined.

2)The second way is to use _var_. Using var allows for the value to be changed anywhere in the code.

3)The third way is to use _const_. A variable can be defined as an unchangeable constant using _const_.

4)The fourth way is to to not use a defining key words and to just assign a value to the variable.
[Variable Resources](https://www.w3schools.com/js/js_variables.asp)

Javascript supports both the use of explicit functions and methods in different situations.
Javascript functions are defined using the function keyword followed by the function name, and a bracket with parameters if required.
![image](https://user-images.githubusercontent.com/76875002/216785486-0f0f3744-595f-4cd0-9208-1a98e25c8327.png)
[Functions Resource](https://www.w3schools.com/js/js_functions.asp)

In recent years it has become industry standard to use Node.js as a run time environment for JavaScript applications. It saves time and adds simplicity to projects because if your project is running on a Node server (your computer), then you no longer need an HTML file to run your JavaScript program. Without Node, you would have to interact with your JavaScript code using the HTML file that is interpreted on an internet browser. This means you would need to use an input box on a webpage to collect information, and you would not be able to use your command line interface. 

[Node Resource](https://www.codecademy.com/article/what-is-node)

I haven't seen this in other languages but JavaScript supports the use of strict comparison in addition to regular comparison. The regular, ==, comparison applies type conversion before comparing. For example 0 and '0' would be equivalent. Strict comparison, ===,  does not convert anything. 0 and '0' would not be equivalent. Only identical values  of the same type are equal.





# Supported Paradigms
Javascript supports the object oriented paradigm using classes.
Classes can created using the class keyword. Classes can have properties or values that are specifically connected to the object. Object properties can be accessed in the class using the _this_ keyword. Properties can be added to a class using the constructor function. Javascript's object oriented paradigm supports inheritance from parent objects. This can be done using the extends keyword to extend from the parent class, and using the super operator which passes parameters to the parent.

Methods are similar to functions but do not require the function keyword, and they belong to objects and classes. Methods that return a property require the get keyword, while methods that change a properties value require the set keyword.
[Method Resource](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions)

JavaScript is a single threaded language though it allows for synchronous and asynchronous programming. To achieve asynchronous programming promises, async and await. Promises run one function when the situation is successful and another one when unsuccessful, and they are able to pass data to these function. Another alternative is to use the await keyword which pauses data assigning until a promise has been resolved.
[Async Resource](https://www.freecodecamp.org/news/asynchronous-javascript-explained/)





# Data structures and Libraries
JavaScript supports primitive values like strings, numbers, and booleans- however a variable's type isn't declared when it is being initialized. JavaScript uses dynamic typing to assign its type for us. It also uses weak typing. This means that a variable that was a number before can be reassigned to be a string- a variable can be reassigned to any type of value.

The only natively supported data structures are arrays and objects. Objects can be used to construct other data structures. In JavaScript an object is a set of name and value pairs.

![image](https://user-images.githubusercontent.com/76875002/219429278-e547b1cf-14b2-42de-8207-fd6db5ae1767.png)

Properties can be accessed using the dot notation and the property name. For example the car's type can be accessed by using car.type. Similarly to classes, objects can also have methods, and they are initialized without the function key word.

![image](https://user-images.githubusercontent.com/76875002/219434299-877a8d61-ce84-480c-ac23-f42055028a46.png)

[Data Structures Resource 1](https://www.w3schools.com/js/js_objects.asp)
[Data Structures Resource 2](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/#trees)

One of JavaScript's benefits is its ability to provide access to a large number of libraries to import. For this assignment I imported features from 'fs' for file interactivity, from 'axios' to facilitate requests and from 'node' to access the standard 
communication streams. Libraries are very helpful.

That is why Node has a packet manager/very large code repository called npm. In fact it is the largest software repository in the world. npm is why libraries have become such a large part of JavaScript's strengths. 

npm should not be confused with NVM. NVM stands for Node Version Manager. Instead of directly downloading Node.js by yourself, NVM does that for you. Its benefit over downloading Node yourself, is that NVM allows for multiple versions of Node to be downloaded and for the running Node to be interchanged with other versions of Node, depending on the project. Without Node, you would have to delete your current Node version and install another one every time you want to switch, which is a lengthy process.

[npm+NVM Resource 1](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/)
[npm+NVM Resource 2](https://plainenglish.io/blog/how-to-use-npm-and-import-export-modules-in-javascript)





# Under the hood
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

# Things That Surprised Me + Take Aways
Something I learned quite late was that the style guide recommends the use of using 2 spaces as opposed to indentation as different editors interpret tabs differently. Before learning about this I was quite confused about the inconsistency of the spacing sometimes.

I found some additional steps needed to be taken, and some normal JavaScript things didn't always work. For example I needed to create a package.json file in order to get importing to work.
![image](https://user-images.githubusercontent.com/76875002/219453576-02a26267-cde7-40c6-acc4-e3011814bee5.png)
Once I implemented this, I could no longer use "require" for importing.

As the project progressed I began to see how JavaScript behaved differently from other languages I like, Java and Python for example. Tasks that could be achieved simply like input/output interactions and file reading were less straightforward in JavaScript due to unexpected asynchronous behaviors. Tasks were being completed in seemingly the incorrect order. It complicated simple tasks that are much simpler in other languages. And it is my least favorite thing about JavaScript. 





# What is Javascript good for?. 
Initially JavaScript was created to make websites interactive. JavaScript is the only language that allows you to manipulate the DOM. This pretty much means that JavaScript can edit anything in a webpage's HTML and CSS files. This is why JavaScript is well suited for front-end programming. JavaScript is also widely used for backend programming due to the ability to have code run on a Node server. Now with Node servers, its functionality has been extended to beyond websites as well.





