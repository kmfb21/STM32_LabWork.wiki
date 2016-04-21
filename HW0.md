# Background

In order to reinforce your undertanding of pointers and structures,
we will give a few home work assignments that exercise these skills.

# RPN Calculator


For this assignment you will need to build an RPN (postfix) calculator like HP calculators and the Unix "dc" command implement. In RPN notation the operator goes at the end of the expression. You can think of this as scheme written in reverse and with no parentheses. For example to add 5 and 7 you would write:

 5 7 +

or if you typed

5 7 + 8 * 2 - 9 /
 
 this would compute 
 
 ((5 + 7) * 8 - 2) / 9 
 
which is 10.


You should implement this calculator by using a linked list 

	 typedef struct CELL *LIST;
	 
	 struct CELL {
        int val;
        LIST next;
        };
        
   
        
 to store the numbers that are read in and intermediate values of the
calculations. This list is called "the stack" for reasons that should
become clear in next weeks lecture.  Any time you read in a number you
want to immediately add it to the front of the list (this is called a
"push"). Any time you read a binary operator like "+", you should
remove the front two values from the list, perform the operation
(e.g. addition) to those values and add the result back to the front
of the list.

For example, one can push a new element as

    extern LIST stack;

    push(int val) {
       LIST c = (LIST) malloc(sizeof(struct CELL));
       if (c) {
          c->val = val;
	  c->next = stack;
	  stack = c;
       } else { /* handle error */ }
     }

Your pop function should return a value and deallocate the
cell.  You need to consider how to handle the case operations
that attempt to read from an empty stack.
         
!!! WARNING !!!

It is very easy to forget to deallocate a piece of memory when you are done with it. You are expected to free() each CELL when you are done with it. Also you should be sure to free() all the cells in the LIST before your program exits.

#Input

The program should accept input that is a sequence of:

* Integers, such as 3.
*  Binary operators which operate on the front two elements of the stack: * + - and /

* miscellaneous commands:

	- p prints the top element and leaves the stack unchanged.

	- f prints the entire contents of the stack, top to bottom, with each entry on a separate line, and leaves the stack unchanged.

	- c clears the stack completely.

	- q quits the program

	- EOF quits the program


Input items must be separated by whitespace.
We recommend that you use the
[scanf()](http://www.cplusplus.com/reference/cstdio/scanf/)
function with the "%s" format to read the next bunch of non-whitespace into a string buffer. Then you can use the isdigit() and atoi() functions to check if the input characters are digits and if so convert the string into an integer.
Beware of the impact of the operating system on the input stream. Usually (under UNIX) nothing on a keyed line is available to the program until the newline has been passed (allowing things like backspace to work). That is, a whole line may be "buffered" within UNIX until a newline occurs, which lets the entire line pass to your program. So, unless you send a newline after each of the input characters, you may feel that you deserve some output before your program has even seen it.

# Output

No output is generated except as a response to a p or f command, except for error messages that you might invent. Each response should appear on its own line.
Error responses should also appear on their own lines. If your program receives incorrect input (such as a "+" command when the stack is empty), you should:
Print a useful error message,
Ignore the offending input item, and
Move on to the next one

# Test data

You can use the "dc" command as a guideline for how your program should behave. Just keep in mind that you only have to implement integers ("dc" can do floats but your program shouldn't) and you only have to implement the commands we have listed ("dc" has many more commands available).
For example here is an input that both "dc" and your program should be able to run: 

	$ dc
	+
	dc: stack empty
	3 4 5
	6
	p
	6
	f
	6
	5
	4
	3
	+
	f
	11
	4
	3
	-
	f
	-7
	3
	/
	f
	0
	q
	
Also since your program should treat newlines the same as any other whitespace, the input can all be put on one line:

	$ dc
	+ 3 4 5 6 f + f - f / f q
	dc: stack empty
	6
	5
	4
	3
	11
	4
	3
	-7
	3
	0

# Submission

You should create a directory in your 335 git repostitory called "HW0".  This
directory should contain three files:

	makefile
	rpn.c
	tests
	
It should be possible to build your program by typing "make" creating a binary called rpn  and execute it either from the command line.  The "tests" file must contain a sequence of calculator commands that thoroughly exercise your code.   The results of the following should be identical:

	cat tests |./rpn
	cat test | dc

You will be graded on the clarity of your code -- it should be clean, easily read C -- its correctness, and the quality of your test cases.
 