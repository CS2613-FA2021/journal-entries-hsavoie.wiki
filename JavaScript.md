![JS LOGO](https://user-images.githubusercontent.com/43451030/138764816-f99583da-480a-4c26-9194-9bb151c8f5a3.png)

### **Introduction**

***
The following journal entry is organized as follows:
> 1. Variables
> 2. Arithmetic
> 3. Syntax
> 4. Conditional Statements and Loops
> 5. Data Structures
> 6. Inheritance
> 7. Built-In Functions
> 8. Objects
> 9. Anonymous Functions
> 10. Supported Paradigms
> 11. Modules
> 12. Asynchronous Programming
> 13. Memory Management
> 14. HTTP Requests
> 15. Testing
> 16. References

### Variables
***
Variables in JavaScript are defined by the term 'var'. You use an equal sign, =, to assign it a value. Variables could also be assigned by using the term 'let', however when you 'let' a variable equal something, you cannot change in later in your program. 
Another way to identify a variable is by the term 'const', which again these defined variables cannot be redeclared.

<img width="200" alt="variables" src="https://user-images.githubusercontent.com/43451030/138765620-1ba64fc5-0cff-4d07-ad7d-e9bd7924f1ad.PNG">

Similar to python, the variable's datatype does not have to be stated when introducing it. A variable could be a numeric value, a string, true or false(boolean), or an object. 

### Arithmetic
***
JavaScript supports basic math arithmetic such as:

<img width="349" alt="math arithmetic" src="https://user-images.githubusercontent.com/43451030/138764475-cd64684a-9562-49aa-a640-c1901ee2678b.PNG">

[Source](https://www.w3schools.com/js/js_arithmetic.asp)

### Syntax
***
All strings are places in between double quotation marks - example: s = "string". JS comments are the same as java, which is by using two slashes, '//', or '/*' to start and '*/' to end. The syntax for defining a function is also the same as java.

<img width="240" alt="syntax" src="https://user-images.githubusercontent.com/43451030/138766132-bf4ae9d3-94d4-4f73-b5f2-3bcd4ccdbf20.PNG">

### Conditional Statements and Loops
***
Again, like Java, JS supports if, else, else if and switch statements the same way. For loops, JS has while loops, for loops, for in loops and for of loops. I've noticed that you need to have three equal signs, ===, for stating "if X equals Y", and two equal signs with an exclamation mark, !==, for not equals.

### Data Structures
***
A few known Javascript data structures are: arrays, queues, linked list, and trees, which have all been previewed in Java courses prior. They have the same implementation structure.

### Inheritance
***
You can extend classes into other classes. This is accomplished by including the term "extends". For example: you can create a Person object in one file, then another file create a Student object. A Student is a person, therefore includes all the same attributes as a Person object with some extra added on. In your Student, when you claim "class Student" you will follow it by "extends Person". One you have extended a new class to contain attributes from another, you save yourself redundancy as you can use the term "super" to extend all the same work from the other class to your new one.

<img width="127" alt="Inheritence" src="https://user-images.githubusercontent.com/43451030/138767584-e044806b-4208-48ae-8a2a-5e31906f4cd5.PNG">

### Built-In Functions
***
One useful built-in function is the split string. By using the function .split(), you can break a string up into individual pieces.

Reference: https://www.javascripttutorial.net/javascript-string-split/

To view more, here is a [list of built-in functions](https://www.tutorialspoint.com/javascript/javascript_builtin_functions.htm) divided based off their category.

### Objects
***
In JavaScript, almost everything is an object. You can create your own objects too. There are multiple ways to create an object in JS. The 5 main ones are:
1. Object literals 
2. Using object.create() 
3. Using function with the key word new 
4. Creating a factory function with closures
5. Using JavaScript classes

This [video](https://www.youtube.com/watch?v=UrM9xgPxq1E) demonstrates each of the 5 ways listed above.

Another reference for is available [here](https://www.freecodecamp.org/news/a-complete-guide-to-creating-objects-in-javascript-b0e2450655e8/).

### Anonymous Functions
***
JavaScript allows for anonymous functions, which refers to functions without names. An example of a format for identifying an anonymous function is by having const x = function(){, then in your parenthesis, you include what you want the function to do. So this is formatted the same way as any normal function. 

When we want to call the anonymous function, you make use of the variable. In the example I gave above, you would simply state 'x()' and fill in the parentheses. 

<img width="297" alt="NormalVSAnon" src="https://user-images.githubusercontent.com/43451030/138768262-7c213887-a997-434f-bfa6-728a1e0dc4ea.PNG">


A good rule of thumb is if you're planning on using the function multiple times, you may want to name it. But, anonymous functions are simple and convenient for functions you only use once.

Slightly off topic, but if you scroll down on [this page](https://en.wikipedia.org/wiki/Anonymous_function#List_of_languages) to "List of languages", you will see the list of languages that support anonymous functions. I honestly did not know this was a thing until right now and it was interesting to see how this is supported in other languages I am familiar with, yet have never made use of.

[Reference](https://www.javascripttutorial.net/javascript-anonymous-functions/)

### Supported Paradigm
***
In JavaScript, everything is passed by value. The following url from [javascripttutorial.net](https://www.javascripttutorial.net/javascript-pass-by-value/) explains passing by value very clearly.

JavaScript is a dynamically typed language. A language is dynamically typed if the type is associated with run-time values, and not named variables/fields/etc. Unlike Java itself being statically-typed, JavaScript and Python are both dynamically-typed.

Finally, JavaScript supports both Imperative and Declarative Styles. [This article](https://dzone.com/articles/imperative-vs-declarative-javascript) dives into the details of and their pros and cons.



### Modules
***
You can turn your JS files into modules by exporting it, which allows other programs to import it. Modules are independent and reusable pieces of code. They are created by splitting your larger program into smaller logical parts (or dependencies). To interchange functionalities between your JavaScript modules, you use the import and export keywords. These are great for splitting your applications logic into smaller pieces.

[Helpful Module Cheatsheet](https://www.samanthaming.com/tidbits/79-module-cheatsheet/)

### Asynchronous Programming
***
The concept of asynchronous program is to complete jobs at the same time or in parallel. Contrary to this is synchronous, which we tend to be more familiar with. Synchronous means steps are done one after another.

The pros to asynchronous programming is it will save time as you are completing multiple tasks at once. This is a familiar concept in one of my other courses, operating systems, referred to as Threading. JavaScript also supports asynchronous programming, in which will result in a faster execution than synchronous.

![synchvsasynch](https://user-images.githubusercontent.com/43451030/138777207-af70f7ce-5790-4b6c-8545-63c9e7c46f78.png)


### Memory Management
***
JavaScript automatically allocates memory when objects are created. This further implies that this memory is also released (free) when these objects are no longer in use (garbage collection). There is no explicit way to allocate or free memory in JavaScript. We do not need to worry about it :)

### HTTP Request
***
Although you can make HTTP requests via other languages, JavaScript is commonly known for web development/front end development. HTTP Requests allow us access to resources from a URL. 

In JavaScript there are a few ways you can achieve an HTTP request. This 
[source](https://www.freecodecamp.org/news/here-is-the-most-popular-ways-to-make-an-http-request-in-javascript-954ce8c95aaa/) goes over some of the ways. 

In question 3, we made use of [Rapid API](https://rapidapi.com/hub) which gives us a bucket of APIs to make use of. 


We also have JSON which is a format for storing and transferring data. JSON is often used when data is sent from a server to a web page. We can convert JSON text over to a JavaScript object. 

<img width="636" alt="json" src="https://user-images.githubusercontent.com/43451030/138778425-e8f1011b-085d-4ce7-98cf-89cbe78d725c.PNG">


[This page](https://www.w3schools.com/js/js_json.asp) provides an overview of JSON

While [this page](https://medium.com/@punitkmr/difference-between-javascript-object-vs-json-object-80be4bc752c0) compares and contrasts JSON from JS.




### Testing
***
The top 5 Testing Frame works that came up in my research were 
1. MochaJS
2. JEST
3. Jasmine
4. Karma
5. Puppeteer

[This link](https://www.browserstack.com/guide/top-javascript-testing-frameworks) touches on each one and their benefits.

### References
***
[Arithmetic](https://www.w3schools.com/js/js_arithmetic.asp)

[Split String](https://www.javascripttutorial.net/javascript-string-split/)

[Built-In Functions](https://www.tutorialspoint.com/javascript/javascript_builtin_functions.htm)

[Video on Creating Objects](https://www.youtube.com/watch?v=UrM9xgPxq1E)

[Creating Objects](https://www.freecodecamp.org/news/a-complete-guide-to-creating-objects-in-javascript-b0e2450655e8/)

[List of Languages](https://en.wikipedia.org/wiki/Anonymous_function#List_of_languages)

[Anonymous Functions](https://www.javascripttutorial.net/javascript-anonymous-functions/)

[Declarative vs Imperative](https://dzone.com/articles/imperative-vs-declarative-javascript)

[Helpful Module Cheatsheet](https://www.samanthaming.com/tidbits/79-module-cheatsheet/)

[HTTP Requests](https://www.freecodecamp.org/news/here-is-the-most-popular-ways-to-make-an-http-request-in-javascript-954ce8c95aaa/)

[JSON](https://www.w3schools.com/js/js_json.asp)

[JSON VS JS](https://medium.com/@punitkmr/difference-between-javascript-object-vs-json-object-80be4bc752c0) compares and contrasts JSON from JS.

[JS Testing](https://www.browserstack.com/guide/top-javascript-testing-frameworks)