### **Introduction**

![MATLAB-Symbol](https://user-images.githubusercontent.com/43451030/143500018-647ce644-ffb9-4af3-947f-d14d50010345.jpg)


***
The following journal entry is organized as follows:
> 1. Variables
> 2. Arithmetic
> 3. Syntax
> 4. Conditional Statements
> 5. Loops
> 6. Graphing
> 7. Matrices
> 8. Built-In Functions/Packages
> 9. Memory Management
> 10. Personal Take
> 11. Helpful Learning Resources
> 12. References

### Variables
***
To initialize a new variable, enter the variable name in the Command Window, followed by an equal sign (=) and the value you want to assign to the variable. In MATLAB, you don't need to specify the datatype - although MATLAB does support numerical values, characters and strings, tables, structures, arrays, and so on. 

Here is some examples of how you would initialize variables in MATLAB:


`x = 47;`

`y = 5.2;`

`A = [1 2 3; 4 5 6; 7 8 9];`

In MATLAB, variables are passed by reference. For example: whenever a method call has arguments, those are pointing to an address. 

### Arithmetic
***
MATLAB has 3 categories for their arithmetic: Basic Operations, Modulo/Division/Rounding, and Custom Binary Functions

For Basic Operations we have the usual:
* add (+)
* sum (which sums the elements of an array)
* subtract (-)
* multiplication (.*) along with Matrix multiplication (*)
* division (/)
* powers (.^)

MATLAB supports modulo by using the term **mod** which gives the remainder after division.
Finally there is a custom binary function labeled **bsxfun** which you can apply an operation to two arrays with implicit expansion enabled. 


### Syntax
***
First thing to note is that MATLAB runs on its own software. This is a relatively expensive subscription, but the tool has everything you need. You run your program right within MATLAB itself. 

![MATLAB look](https://user-images.githubusercontent.com/43451030/143685378-7a2110e2-ed95-4eb3-b131-ad6f2b9dbdc4.PNG)


MATLAB environment behaves like a super-complex calculator. You can even enter commands at the >> command prompt. Once you give MATLAB a command, it is executed right away as it is an interpreted environment.

![MATLAB Math](https://user-images.githubusercontent.com/43451030/143685305-5c50fb9a-706e-4f94-826a-934f4b0f9916.PNG)


https://www.tutorialspoint.com/matlab/matlab_syntax.htm

The semicolon ( **;** ) is used at the end of each line in MATLAB to indicate the end of a statement. 

Single line comments are used by the percent sign symbol, **%**.
For longer comments, you can use **%{** to open then **%}** to close.

### Conditional Statements
***
MATLAB supports conditional statements

`if x < 5`

`disp ("x is larger than 5");`

`elseif x == 5`

`disp ("x is 5");`

`else`

`disp ("x is less than 5");`

`end`

In addition to if statements, MATLAB also supports switch statements.


### Loops
***
MATLAB supports for and while loops. These loops can be nested and also ended by using the term 'break' or continued using the term 'continue'. You can view more details [here](https://www.uwyo.edu/ceas/resources/current-students/classes/esig%20help/Windows%20Help%20Files/MatLab/Loop%20Types.pdf).

Example of a simple **for **loop:

`loopValues = [4 5 6];`

`for n = 1:3`

`    disp(loopValues(n))`

`end` 

displays: 4 5 6
 

### Graphing
***
MATLAB comes in handy for graphing. Here are some examples of graphs you can make:

**Scatter Plot**

`x = linspace(0,5,100);`

`y = x + (rand(1,100) * 2);  `

`scatter(x,y);`

![Scatter Plot](https://user-images.githubusercontent.com/43451030/143685282-b2c15242-aee2-4bff-a4c2-0c3072e53151.PNG)



**Line Graph**

`xL1 = 0:3:10;`

`yL1 = sin(xL1)+5;`

`plot(xL1,yL1);`

`xL2 = 0:3:10;`

`yL2 = cos(xL2)+5;`

`plot(xL1,yL1,xL2,yL2);`

`plot(xL1,yL1,'r--o',xL2,yL2,'b:*');`

![Line Graph](https://user-images.githubusercontent.com/43451030/143685249-af08ec66-e0fb-48fe-84bd-e10e7a17aa39.PNG)



**Pie Chart**

`xP = [1 1 2 1];`

`pie(xP);`

`explode = [0 1 0 0];`

`labels = {'Cat1','Cat2','Cat3', 'Cat4'};`

`pie(xP,explode, labels)`

![Pie Chart](https://user-images.githubusercontent.com/43451030/143685270-d7e8fe23-ff6c-45c8-bd89-20eadd123e86.PNG)



**Bar Graph**

`xB1 = categorical({'Small','Medium','Large','Extra Large'});`

`yB1 = [10 21 33 52];`

`bar(xB1,yB1);`

`xB2 = [1990 2000 2010];`

`yB2 = [15 20 -5; 10 -17 21; -10 5 15];`

`bar(xB2,yB2,'stacked')`

![Bar Chart](https://user-images.githubusercontent.com/43451030/143685196-fbfc41cc-9b78-4765-a1c2-342a9228857e.PNG)



### Matrices 
***


### Built-In Functions/Packages
***
MATLAB does provide some useful built-in functions. To name a few: 
* length - to give the length of an array 
* isempty - determines if an array is empty
* sortrows - sorts rows of a matrix/table
* join - combines strings
* convertCharsToStrings - converts character arrays to string arrays
* contains - determines if a pattern is in a string

You can access the extended list of built-in functions [here](https://www.mathworks.com/help/matlab/referencelist.html?type=function&category=index&s_tid=CRUX_lftnav_function_index).


### Memory Management
***
Memory for Arrays: MATLAB allocates a contiguous block of memory and stores the array within that block. MATLAB expends the array according to the alterations made as the program goes on. When copying an array to make a duplicate, MATLAB copies the reference to the original array as oppose to creating a whole new one.

The memory requirements differ for MATLAB data types. [Here](https://www.mathworks.com/help/matlab/matlab_prog/strategies-for-efficient-use-of-memory.html#:~:text=It%20is%20more%20memory%20efficient,requiring%20temporary%20storage%20in%20memory.) is a list of ways you can be more memory efficient when coding in MATLAB.

Working with larger data sets in MATLAB can be dangerous as you may run out of memory. One practice to do to help minimize this risk is to look into [preallocation](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html) when it comes to your arrays  .


### Personal Take
***



### Helpful Learning Resources
***
https://www.mathworks.com/videos/using-basic-plotting-functions-69018.html


### References
***
[Variables](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html)

[Arithmetic](https://www.mathworks.com/help/matlab/arithmetic.html)

[Syntax](https://www.tutorialspoint.com/matlab/matlab_syntax.htm)

[Conditional Statements](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html)

[Loops](https://www.uwyo.edu/ceas/resources/current-students/classes/esig%20help/Windows%20Help%20Files/MatLab/Loop%20Types.pdf)

[Plotting Graphs](https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.html)

[Built-in Functions](https://www.mathworks.com/help/matlab/referencelist.html?type=function&category=index&s_tid=CRUX_lftnav_function_index)

[Memory Allocation](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

[Preallocation](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html) 

[Efficient Use of Memory](https://www.mathworks.com/help/matlab/matlab_prog/strategies-for-efficient-use-of-memory.html#:~:text=It%20is%20more%20memory%20efficient,requiring%20temporary%20storage%20in%20memory.)