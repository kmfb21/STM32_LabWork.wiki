# Lab 2: C and GDB

## Overview

The goal of this lab is to become more familiar with the C programming language and introduce you to the standard C debugger, gdb. There are three parts:
* gdb tutorial.
* Write your own version of the Unix wc utility.
* Write your own printf.

This week you will be running your programs under Linux. You'll be running code on the STM32 in two more weeks!

## 1.0 GDB

A debugger is a program that lets you start and stop a program and examine its state at any point. You can examine the contents of variables or arbitrary memory locations, see when any statement is executed, see exactly where a program crashed, and much more.

When you are writing a computer program, very seldom does the first version work. Theoretically, you could think very hard and read lots of documentation and figure out the problem that way, but debuggers give you an alternative. They enable you to look at what the program is doing. You can see what's really happening, rather than think or guess what is happening.

gdb, the GNU debugger, was written by the same people who wrote gcc. It uses simple text commands, similar to the bash shell. Its simplicity enables it to work under the most primitive environments as well as the most sophisticated. gdb supports a vast number of CPUs, including the ARM (the microprocessor used in the Goofy).

**Work through this [gdb tutorial](https://www.cs.indiana.edu/classes/c335-geobrown/labs/gdb_Tutorial.html).**

### 1.1 Notes:

* The main.c and prime.c programs are at the end of the tutorial. The instructions say to copy them from the linux machines; this doesn't work. There are links to the programs here, you will need to copy and paste them into Emacs and save. - [main.c](https://www.cs.indiana.edu/classes/c335-geobrown/labs/gdb_Tutorial.html#main_c), [prime.c](https://www.cs.indiana.edu/classes/c335-geobrown/labs/gdb_Tutorial.html#prime_c)
* The tutorial assumes the operating system is set up to generate core-dump files when a program crashes. The mine isn't set up this way by default, since people have no use for these core files unless they are debugging, they take up a lot of space, and people often forget to delete them. To enable them, run this command at the shell prompt:

``` bash
[bhimebau@batman:~] $ ulimit -c unlimited
```

Contrary to what the tutorial says, the core files are not named core, but core.<some number>. When you invoke gdb on a core file, you have to specify the full file name, not just core.

When you're done, you should know how to:

* set breakpoints
* step through a program
* examine program variables

## 2.0 wc

Next you will write your own version of the Linux wc (word count) program. To see what wc does, make a plain-text file called haiku containing this text:

```
Ancient pond
Frog leaps
Splash!
```

Here's how to run wc on the file:

``` bash
[bhimebau@batman:~] $ wc < haiku
 3  5 32
```

The results mean: 3 lines, 5 words, and 32 characters (bytes). (If you manually count all the characters, do you also get 32?) The < means to hook up wc's standard input to the haiku file.

You can find out more about wc by typing man wc. In your version, though, don't bother implementing any command-line options or reading the names of files from the command line. Just read from the standard input—called stdin in Unix.

Name your source file mywc.c. When you compile it into an executable file called mywc, you should be able to run it like this:

``` bash
[bhimebau@batman:~] $ ./mywc < haiku
 3  5 32
```
## 2.1 Reading from stdin

Here is a common C idiom for reading all characters from the standard input:

``` c
int c; /* current character */
...
while ((c = getchar()) != EOF) {
  /* do something with c */
}
```

A few notes about this idiom:

* c is declared as an int, not a char.
* The syntax inside the while condition means "call getchar(), assign the result to c, and execute the code between the { } only if the result was not EOF." The syntax is terse, but you should make sure you understand it.
* EOF is not a character. It's a special number, defined in stdio.h, guaranteed to not be equal to any number that can possibly stand for a character. It accomplishes that by taking up more than 8 bits (characters take only 8 bits). This is why c is declared as an int rather than a char.

### 2.2 Whitespace

How do you tell where one word ends and another begins? The rule is: words are separated by "whitespace". Whitespace is traditionally defined to be any of these six characters:

|name|representation in C|
|:---|:------------------|
|space|' '|
|tab|'\t'|
|carriage return|'\r'|
|line feed (newline)|'\n'|
|form feed|'\f'|
|vertical tab|'\v'|

(Of course none look like anything, because they're whitespace.)

It's legitimate to compare an int with a character. So, for example, you can write:

``` c
if (c == '\t') {
  ...
}
```

### 2.3 Printing numbers in C

Lastly, here is the usual way to print a number in C. You call the standard library function called printf, as in this tiny program:

``` c
#include <stdio.h>

int main() {
  int n = 17;
  printf("A haiku consists of %d characters in Japanese.\n", n);
  printf("In hexadecimal, that would be %x.\n", n);
}
```

The %d or %x gets replaced by the second argument to printf. The first argument is called the **format string**.

*printf* can do a lot, including print many numbers within the same format string, and print in different formats. Type man printf to see some thorough but very terse documentation.

## 3.0 Your own *printf*

Now you're going to do something harder: write your own version of *printf*.

This version of *printf* is scaled down to do only the most common kinds of formatting. The reason for this is that the full version of *printf* is very large, and embedded systems like the STM32 have significant memory constraints. In embedded systems, care must be taken not to waste memory on code that does not end up getting executed.

We give you the skeleton of the *myprintf* function. Your job is to fill in the missing pieces. The missing pieces are three functions: *printint*, *printstring*, and *printhex*. myprintf calls these functions to do most of the hard work.

Here's the skeleton of *myprintf*. Copy it into a file called **myprintf.c**. Feel free to copy and paste; the skeleton contains some fancy stuff, using stdarg.h, to handle a variable number of arguments. That's what the calls to va_start, va_arg, and va_end do. For this assignment, you don't need to understand how they work.

``` c
#include <stdarg.h>
#include <stdio.h>

void myprintf(const char *fmt, ...) {
    const char *p;
    va_list argp;
    int i;
    char *s;

    va_start(argp, fmt);

    for (p = fmt; *p != '\0'; p++) {
        if (*p != '%') {
            putchar(*p);
            continue;
        }
        switch (*++p) {
        case 'c':
            i = va_arg(argp, int);
            putchar(i);
            break;

        case 'd':
            i = va_arg(argp, int);
            printint(i);
            break;

        case 's':
            s = va_arg(argp, char *);
            printstring(s);
            break;

        case 'x':
            i = va_arg(argp, int);
            printhex(i);
            break;

        case '%':
            putchar('%');
            break;
        }
    }
    va_end(argp);
}
```
The three missing functions that you need to write should call putchar, one character at a time, to produce the desired output. Here are some sample calls to myprintf and what they should print:

|call    |should print|
|:-------|:-----------|
|myprintf("Nothing much\n");|` Nothing much `|
|myprintf("The letter %c\n", 'A');|` The letter A `|
|myprintf("A string: %s\n", "Splash!");|` A string: Splash! `|
|myprintf("The number %d\n", 11);|` The number 11 `|
|myprintf("The number %x in hexadecimal\n", 11);|` The number b in hexadecimal `|
|myprintf("%d is a negative number\n", -5);|` -5 is a negative number `|
|myprintf("The number %d\n", 'A');|` The number 65 `|
|myprintf("The number %x in hexadecimal\n", 'A');|` The number 41 in hexadecimal `|

The following section explains the last two results, among other things you need to know for this assignment.

### 3.1 ASCII codes

There is a difference between a digit, and the ASCII code for a digit. An ASCII code is a number that represents either a printable character (a letter, digit, or punctuation mark) or some simple action to take at the output device that is printing characters (like "newline" to start a new line of text, or "bell" to make a beep). Most hardware that deals with characters, such as printers and keyboards, responds to or generate ASCII codes.

On the web it is easy to find a chart of all the ASCII codes. Notice that the letter A has the ASCII code 65. When a program sends the ASCII code 65 to your shell or emacs window, it appears as the letter A. When you press the capital A on your keyboard, it sends the code 65 to the CPU. The digit 0, perhaps somewhat confusingly, has the ASCII code 48. If you print the byte 48 to the shell window, it will appear as a 0.

Notice that the ASCII code of each digit is the digit plus 48. So, if digit contains a decimal digit (in the range 0 to 9) that you'd like to print, then:

```
ascii_digit = digit + 48;
```

sets ascii_digit to the ASCII code that represents digit. An equivalent, somewhat clearer way to write that in C is:

```
ascii_digit = digit + '0';
```

The C compiler understands a character in single quotes, like '0', to mean the ASCII code of that character, represented as an 8-bit value of type char. Smaller integers are automatically converted to larger ones, so '0' is just another way of writing 48 in an expression involving values of type int. Both end up as the same bit pattern inside the computer.

A two-digit number needs two ASCII codes in a row, so (in decimal), the number 24 would come out as ASCII code 52 followed by 54 (a '2' followed by a '4').

Essentially, the job of your code that implements %d and %x is to convert a number into a sequence of ASCII codes that print out as the (decimal or hexadecimal) representation of that number.

### 3.2 % and /

The C language provides a handy operator for "peeling off" the last digit from an integer: the modulus operator, indicated by the % sign. The modulus operator returns the remainder after dividing its first operand by its second operand. So, a % b is the remainder after dividing a by b. This is handy for peeling off the last digit of a number, because taking the remainder after dividing by 10 gives you the last digit. For example:

```
digit = n % 10;
```

In C, when you divide one integer by another, using the / operator, you get the quotient and the remainder is thrown away. So, for example, 11 / 4 will result in 2, since 4 goes into 11 twice (leaving a remainder of 3, which is thrown away). (This only applies to integers. When you divide floating-point numbers you get another floating-point number: there is no quotient and remainder in floating-point arithemetic.)

This makes / handy for removing the last digit from a number. This statement:

```
n = n / 10;
```

divides n by 10 and throws away the remainder. So, in effect, it removes the last (decimal) digit from n and moves all the remaining digits (if any) one position to the right.

### 3.3 Hexadecimal

Hexadecimal, commonly called "hex", is simply base 16, as opposed to the base 10 ("decimal") that we normally use. The rightmost digit is the 1's digit, the next digit is the 16's digit, the next one is the 256's digit, and so on (as opposed to 1's, 10's, 100's, and so on). Hexadecimal is handy for bit patterns because each hex digit corresponds to four bits, unlike decimal, where there is no simple correspondence between digits and bits.

|` hex digit `|` decimal number `|` binary number `|
|:-------:|:------------:|:-----------:|
|0|0|0000|
|1|1|0001|
|2|2|0010|
|3|3|0011|
|4|4|0100|
|5|5|0101|
|6|6|0110|
|7|7|0111|
|8|8|1000|
|9|9|1001|
|a|10|1010|
|b|11|1011|
|c|12|1100|
|d|13|1101|
|e|14|1110|
|f|15|1111|

In the C language, you can represent constants in hexadecimal by preceding them with 0x. So, for example, 0x41 represents the decimal number 65. (4 × 16 + 1 = 65.) Similarly, 0x2a4 = 676. (2 × 256 + 10 × 16 + 4 = 676.)

You don't need to bother handling negative numbers specially in this assignment: for the hex conversion algorithm to work for negative numbers, you need unsigned arithmetic, which we have not covered yet.

### 3.4 Testing

There should not be a *main* inside **myprintf.c**. *myprintf* is a library function, which should be easy to include in any program, rather than a complete program itself.

To test *myprintf*, make a file called **test.c**. This .c file will contain *main* and call *myprintf* with various combinations of formatting characters and other arguments. You should be able to tell by looking at test's output if myprintf really works.

You'll need to declare the prototype of your print function in your test program:

``` c
extern void myprintf(const char *, ...);

int main()
{
    ... test code ...
}
```

To compile your print function and test program do:

```bash
gcc -g -o test test.c myprintf.c
```

The -g option tells gcc to include debugging information in the executable file (test). gdb needs that information to work (hint, hint).

Turning in your work

The submission deadline is before lab on Thursday (by 5:00pm) and before lab on Friday, (by 9:00am and 12:15pm, respectively) Submit your work by adding a directory Lab2 to the github repository you created for submissions. This directory should contain:
* mywc.c
* myprintf.c
* test.c
* report.txt

## 4.0 Submission Information


** [Guidelines for Commenting Code in Homework and Laboratory Assignments](https://www.cs.indiana.edu/classes/c335/C335_CommentingStandard_S13.pdf).**


### 4.1 Assignment Scoring [100 points total]

* Lab Report (report.txt) **[15 points]**
    * Properly formatted including name *[2]*:
    * Results *[3]*:
    * Difficulties *[5]*:
    * What did you learn *[5]*:
* Word Count C File (mywc.c) **[30 Points]**
    * Heading Comment Block and Comments *[3]*
    * File Compiles *[3]*
    * Compiled executable performs exactly as required *[24]*
* Printf and Test C files (myprintf.c and test.c) **[55 points]**
    * Heading Comment Block and Comments in both files *[6]*
    * Both Files Compile *[6]*
    * Compiled executable "test" abd library file "myprintf.c" perform exactly as required *[43]*

### 4.2 Lab report details

Using your preferred plain-text editor, make a short (page or so) lab report in a file called report.txt containing the following:

* Your name and username (at the very top, so it's easy to find).
* Results: What did you accomplish? What worked, and what didn't?
* The difficulties that arose (if any) and how you overcame them. (Here's where you can brag about your cleverness.) If you were unable to overcome a difficulty, tell us what the obstacle was.
* Tell at least one thing that you learned. You should be able to look back at your lab reports later (like when studying for exams) and get a nice list of the main things you learned (hint, hint). Or, if you didn't learn anything, say so, and tell what the problem is. If you aren't learning at any point in the course, we want to know so that so we can meet your needs and improve the course.

Remember to commit and push your work !

### 4.3 What to turn in

All files created for this lab: mywc.c, myprintf.c, test.c, report.txt

### 4.4 How to turn it in

Add a lab2 subdirectory to your git c335-submissions repository. Make sure that the files specified above are in this directory. Add, commit, and then push this directory to github.iu.

## Assignment Scoring: [100 Points Total]

* Completed Lab report and other files submitted to your repository [100 points]
