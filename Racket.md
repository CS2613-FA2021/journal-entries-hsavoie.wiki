### **Introduction**

![640px-Racket-logo svg](https://user-images.githubusercontent.com/43451030/142746071-8ccdced0-07a7-44df-89e2-347100b54cfd.png)


***
The following journal entry is organized as follows:
> 1. Variables
> 2. Arithmetic
> 3. Syntax
> 4. Conditional Statements
> 5. Loops
> 6. Recursion
> 7. Built-In Functions/Packages
> 8. XML Parsing
> 9. Memory Management
> 10. Command Line Tools
> 11. Personal Take
> 12. Helpful Learning Resources
> 13. References

### Variables
***
The key word **define** is used to declare variables

``(define y 4)``

``(define listNums (list 1 2 3 4))``

Racket values include numbers, booleans, strings and byte strings.
booleans return #t or #f
strings: double quotation marks


### Arithmetic
***

[Here](https://download.racket-lang.org/docs/5.0/html/htdp-langs/beginner-abbr-prim-ops.html) you can find the list of operations supported in Racket.


To give some examples: 
* addition/subtraction
* multiplication/division
* modulo
* greatest common divisor

And you code these functions as so:

``(+ 2 5) ; returns 7 ``

``(* 3 2) ; returns 6 ``

As you can see, you place the operation first, then the numbers.
In my opinion, I think this is a bit more confusing than how we've dealt with operations in other languages such as Javascript and Python. The syntax in those languages you would read as you would hand write a mathematical operation. 

### Example of Dr. Racket Layout
***

![example](https://user-images.githubusercontent.com/43451030/142746094-a1e49594-9a89-4c83-8067-60602cc22dfd.png)


### Syntax
***
The syntax is quite unique, especially compared to other languages such as Java and Python. Harder to read and may look messy.
`;returns if two numbers are divisible
(define (is-divisible x y)
  (cond
       [(and (zero? (modulo y x)) (not (= y x))) #t]
       [else #f]
       )
)
`

At first glance, a reader may find this overwhelming and intimating. However when this snippet of code is actually broken down into pieces and explained each step, its not so bad. 

For commenting, the semi colon (;) is used for ``;short comments`` and you use this syntax: ``|# for longer comments |# ``


### Conditional Statements
***
Conditionals in Racket are also a little trickier to read as the condition along with the outcome for it are all on the one line

`(cond
   [(positive? -5) (error "doesn't get here")]
   [(zero? -5) (error "doesn't get here, either")])
 `

Conditions are introduced by using the key word **cond**


### Loops
***
Loops can also be utilized in Racket. They are used for strings and/or lists.
`> (for ([i '(1 2 3)])
    (display i))
;returns 123`

Racket makes use of **for** loops. 

### Recursion
***
We have seen recursion pretty often throughout the racket assignment questions. We tend to use recursion as opposed to loops as it allows us to have more control.

The concept of recursion is to have a scenario either be one of two cases. We have the base case, which is the most simplest break down of what we are trying to solve, then the other case is the steps to break down our idea to the base case. When we code recursion, we have a function that faces a conditional statement asking if it meets the requirements of the base case. Otherwise, we call the function again with alternative parameters to break the idea down. 

` ;factorial example of recursion
  (define (factorial n)
  (if (= n 1)
      1
      (* n (factorial (- n 1)))))
`

Recursion is efficient and clean. We have seen recursion used in other languages, such as Java, so it is not a new topic to Racket.


### Built-In Functions/Packages
***
Each pre-defined datatype comes with a set of procedures for manipulating instances of the datatype in Racket. There is a list with every datatype found [here](https://download.racket-lang.org/docs/5.0/html/reference/data.html)

The function **set-remove** which takes one list and removes any empties was one of the pre-defined functions I used within my assignment to complete a task. 

Here are some examples of other functions: 
* **(string-length str)**: returns the length of a string
* **(char=? char1 char2 ...+)**: compares characters and returns #t if they match
* **(in-list lst)**: returns a sequence of numbers if they're in a given list

### XML Parsing
***

### Memory Management
***
Racket uses both malloc and allocation functions provided by a garbage collector.
The basic collector allocation functions are:
* **scheme_malloc** — Allocates collectable memory that may contain pointers to collectable objects
* **scheme_malloc_atomic** — Allocates collectable memory that does not contain pointers to collectable objects
* **scheme_malloc_tagged** — Allocates collectable memory that contains a mixture of pointers and atomic data
* **scheme_malloc_allow_interior** — Allocates an array of pointers with special treatment 
* **scheme_malloc_atomic_allow_interior** — Allows interior for memory that does not contain pointers
* **scheme_malloc_uncollectable** — Allocates uncollectable memory that may contain pointers to collectable objects


### Command Line Tools
***
There is a such thing referred to as **raco** when programming in Racket, which ties to the command line.

[Here](https://www.cs.utah.edu/plt/popl16/doc/raco/index.html) is an extended list of options under their categories.

### Personal Take
***
In my opinion, I'm leaning more towards not liking Racket. I didn't find this block so bad, but its hard to judge as the assignments were a bit easier than previous ones we have worked with. The syntax is very intimidating and if I didn't attend the lab lectures where Connor explained each line step by step in his examples, I would be feeling very lost.

As Racket is more of a functional language than it is object oriented, I don't think it is the best introductory language. In fact, by learning Racket first, I think looking at Python or Java after that would be more confusing and complicated than it would ever need to be. The syntax of it being all on one line and the formatting of standard functions, such as our mathematical operations, are structured differently than how we would word it on paper or suedo code. 

On a positive note, I did like learning this language. It was different and fun to explore something outside from the standard "popular" languages. It was nice to get an insight as to why it may be useful. I'm not entirely against coding in Racket as I found this assignment to be the most seamless, therefore a positive experience, but with the lack of helpful resources to aid with the language, I think solving a bigger problem with the use of Racket would just be a waste of time. 

To sum everything up, I would use just about any other language I know of at the moment than Racket, but learning Racket was a positive experience in the use of this course.

### Helpful Learning Resources
***
[Video](https://www.youtube.com/watch?v=FoPW4Ji6EAM&ab_channel=colleenlewis)

[Learn Racket in Y Minutes](https://learnxinyminutes.com/docs/racket/)

### References
***
[Built-In Functions](https://download.racket-lang.org/docs/5.0/html/reference/data.html)

[Variables](https://docs.racket-lang.org/guide/Simple_Values.html)

[Arithmetic](https://download.racket-lang.org/docs/5.0/html/htdp-langs/beginner-abbr-prim-ops.html) 

[Conditionals](https://docs.racket-lang.org/reference/if.html)

[Recursion](https://beautifulracket.com/explainer/recursion.html)

[Memory](https://docs.racket-lang.org/inside/im_memoryalloc.html)
