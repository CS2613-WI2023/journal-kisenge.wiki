Whats the scoop on Matlab? What is it good for? All these questions and more will be addressed on this wiki page.


# Syntax + Semantics

Matlab uses three main components for programming- the text editor, the Command Window where output is displayed and the Workspace. The Workspace is where variables in the code are stored. The 'clear' command can be used to clear values from the Workspace, which can help reduce errors from reusing values.

Semicolons can be used to suppress output to the command window. 
Cell array values can be indexed using curly braces like, Array{1,1}.
Table values can be indexed using regular brackets like, Table(1,1)

# Libraries + Data Structures

In Matlab, types do not have to be explicitly declared.

Basic types are supported like numeric types representing integers and floating point numbers, characters/strings and lastly date and time types.

Matlab offers a few data structures that seem similar but are in fact different. The first type is a table which is able to store columns of homogeneous datatypes, and has better performance because of memory efficiency. Similar to tables are cell arrays, though they are less restricted as different data types can be stored in any cell, regardless of column. For calculations tables are better because you cannot apply arithmetic operations to entire cell arrays, unlike tables, instead the operation must happen within each cell.
[Data Structures + Libraries Resource 1](https://www.mathworks.com/help/matlab/data-types.html)


# Supported Paradigms



# Under The Hood

