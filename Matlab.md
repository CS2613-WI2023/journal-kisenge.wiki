Whats the scoop on Matlab? What is it good for? All these questions and more will be addressed on this wiki page.


# Syntax + Semantics

Matlab uses three main components for programming- the text editor, the Command Window where output is displayed and the Workspace. The Workspace is where variables in the code are stored. The 'clear' command can be used to clear values from the Workspace, which can help reduce errors from reusing values.

Semicolons can be used to suppress output to the command window. 
Cell array values can be indexed using curly braces like, Array{1,1}.
Table values can be indexed using regular brackets like, Table(1,1)

If statements can be implemented like so:
![image](https://user-images.githubusercontent.com/76875002/230554628-b7170356-5cfb-434f-a65c-4a2ebbc9c147.png)


For loops can be implemented like this:
![image](https://user-images.githubusercontent.com/76875002/230555009-88acd109-dcc7-45ae-bc1a-a3ec11176cea.png)


And finally while like this:
![image](https://user-images.githubusercontent.com/76875002/230555185-7b7436d1-1fd1-45fb-ac80-29913545570f.png)




# Libraries + Data Structures

In Matlab, types do not have to be explicitly declared.

Basic types are supported like numeric types representing integers and floating point numbers, characters/strings and lastly date and time types.

Matlab offers a few data structures that seem similar but are in fact different. The first type is a table which is able to store columns of homogeneous datatypes, and has better performance because of memory efficiency. Similar to tables are cell arrays, though they are less restricted as different data types can be stored in any cell, regardless of column. For calculations tables are better because you cannot apply arithmetic operations to entire cell arrays, unlike tables, instead the operation must happen within each cell.

In addition to those main data structures I used in this course, there are also categorical arrays, structures, dictionaries and time series.

[Data Structures + Libraries Resource 1](https://www.mathworks.com/help/matlab/data-types.html)
[Data Structures + Libraries Resource 2](https://www.mathworks.com/help/matlab/tables.html)

Matlab offers various add on libraries through the use of "toolboxes". The curve fitting toolbox was used for Q2. Other available toolboxes include a Statistics and Machine Learning Toolbox, a Financial Toolbox, a Signal Processing Toolbox and more. The toolboxes provide the ability to make a number of different calculations and visulizations.

[Data Structures + Libraries Resource 3](https://www.mathworks.com/help/thingspeak/matlab-toolbox-access.html)



# Supported Paradigms


Though not implemented in the assignments, Matlab does support object oriented programming through the use of Matlab classes. Matlab does support the functional programming paradigm. The functional programming paradigm requires the use of pure functions, which is a function that does not affect the state of data external to the function. This is the case in Matlab where only data passed as a parameter can be manipulated. As well data created in a function, unless returned, is not added to the Workspace. Commands are executed in the order they are called, so it could also be considered a procedural language.

Since types are not declared, Matlab uses dynamic typing. MATLAB uses pass-by-value semantics when passing arguments to functions and returning values from functions. This means that when an array is passed to a function, a copy of the array is created so that that the original isn't modified by the function.
Polymorphism is supported using Matlab classes to pass down methods from the parent to the child.



[Supported Paradigms Resource 1](https://www.educative.io/blog/functional-programming-vs-oop)
[Supported Paradigms Resource 2](https://www.mathworks.com/products/matlab/object-oriented-programming.html)
[Supported Paradigms Resource 3](https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html)
[Supported Paradigms Resource 4](https://www.geeksforgeeks.org/polymorphism-in-matlab/)



# Under The Hood

Matlab can be considered a scripting language as Matlab code is interpreted, not compiled. There is an extra payable feature which allows you to compile Matlab projects into stand alone executables, but for the most part Matlab is interpreted. It is written in C and C++. Memory management occurs automatically, as we do not have direct memory control. Memory is saved as data is passed by referenced- there are less copies of data structures needed, as opposed to pass by value. Matlab is able to sometimes allow external garbage collectors to operate to deal with memory management.



[Under The Hood Resource 1](https://www.mathworks.com/matlabcentral/answers/358105-is-matlab-a-compiler)
[Under The Hood Resource 2](https://byjus.com/gate/difference-between-scripting-and-programming-languages/#:~:text=Scripting%20languages%20convert%20high%2Dlevel,machine%20language%20(at%20once).&text=You%20don%27t%20need%20to,languages%20first%20need%20a%20compilation.)
[Under The Hood Resource 3](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)
[Under The Hood Resource 4](https://www.mathworks.com/help/compiler_sdk/java/managing-native-resources.html)



Matlab offers a robust Matlab Compiler Software Development Kit that enables programmers to develop libraries that can be accessed and used in C/C++, .NET, Java, Python and Docker. Matlab also offers External Language Interfaces which enables programmers to call and use code from these other languages within Matlab. Overall Matlab is well suited for interacting with other languages. In addition to this, Matlab offers built in support for communication with the hardware using different methods like serially, over TCP, bluetooth and more.

[Under The Hood Resource 5](https://www.mathworks.com/help/compiler_sdk/index.html?s_tid=CRUX_lftnav)
[Under The Hood Resource 6](https://www.mathworks.com/help/matlab/external-language-interfaces.html)
[Under The Hood Resource 7](https://www.mathworks.com/help/matlab/hardware-network-comm.html)



# Benefits and Uses of Matlab

It is best suited for tasks relating to computations, or numerical manipulations and visualization. 

Something I would probably not use Matlab for would be to design a program's front end. One of its weaknesses is it's speed since Matlab is interpreted and not compiled. The other is more practical but still valid- the price. Matlab though currently free with the school license, it would be quite expensive to get and use, without the cost of additional toolboxes. 

![image](https://user-images.githubusercontent.com/76875002/230553121-3523ce55-0fdf-49e0-85e6-9f2362f1f0ac.png)

As you can see, the cost of a standard plan would be about $1000 USD annually. The cost may be hard to justify for someone is able to use Python libraries to complete the same or similar tasks for free.

For many people, these shortfalls are balanced out with another major benefit which is its ease and simplicity of use. Compared to Racket which has a learning curve and is not the easiest to use, Matlab isn't designed for the sole use of computer science researchers and professors. Its simplicty allows it to be used by people from any field, with a very basic coding foundation.

Personally, if I had to pay I would not/could not purchase Matlab. However, costs aside Matlab is great for easily running computations and calculations. Matlab is widely used which makes finding resources and answers quite simple, in addition to the well written and clear documentation which includes examples. 

Finally, to creatively demonstrate how neat and extensively developed Matlab is, here is the inbuilt mine  sweeper game I discovered you could access.
![image](https://user-images.githubusercontent.com/76875002/230557459-8bccf4ce-0f0a-4f57-bc75-64b261f3254a.png)


[Benefits + Use Resource 1](https://www.javatpoint.com/advantages-and-disadvantages-of-matlab)

