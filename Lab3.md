C335/A593 - Lab 3:
==============================================

Overview: *make* and examining memory
--------

In this lab, you will:

* Make a makefile: **Do this on your own at first**
* Dump memory in gdb: **Do this on your own at first**
* Write a C program to dump memory: **Work with your partner(s) on this**

In this lab, you will **ALSO** work with your team/partner:

1.  Your team will create the final versions of the code files together.
2.  Each teammate will submit exactly the same code files.
3.  Each teammate will submit their INDIVIDUAL report.

## 1.0 make

> **NOTE: Do this on your own before working with your partner**

The principle of *independent compilation* was introduced in class,
along with features of `gcc` that support this, and the `make` command
which automates the building of programs in a manner that minimizes
redundant work after part of the program has been changed. Some of the
main points are:

`make` reads a file called a **Makefile**, which tells which files are
made from which other files (for example, .o files are usually made
from .c files), and what commands need to run to perform the
compilation. Then it looks at the dates on the actual files to see
which are out of date (or missing), and runs all the commands that
need to be run.

A file to generate is called a *target*. A file or target that is
needed in order to generate a target is called a *dependency*.

The following **Makefile** tells how to compile your lab2 assignment. Recall
the targets are at the start of a line. Following the colon is a list of
dependencies. The next line is the command to generate the target. Study
this file for a couple minutes to get a feel for what it can do and the
strange syntax of makefiles.

``` make
	CC = gcc
	CFLAGS = -g
	LDFLAGS =

	mywc: mywc.o
		$(CC) $(LDFLAGS) -o mywc mywc.o

	mywc.o: mywc.c
		$(CC) $(CFLAGS) -c mywc.c

	test: test.o myprintf.o
		$(CC) $(LDFLAGS) -o test test.o myprintf.o

	test.o: test.c
		$(CC) $(CFLAGS) -c test.c

	myprintf.o: myprintf.c
		$(CC) $(CFLAGS) -c myprintf.c
```

As you can see, **.o** files depend on **.c** files, and executable files
depend on **.o** files.

The **-c** option in some of the compilation lines tell the compiler to
produce a linkable object file (with **.o** suffix), rather than an
executable file.

Here's how to run it: **TRANSCRIBE (re-enter)** the above into a file
called **Makefile** in the same directory as the .c files. In the same
directory, type `make mywc` or `make test` into the shell. **You are
STRONGLY ENCOURAGED *NOT* to "copy-and-paste" the code from this file.**
See paragraph after next.

Notice that if you type `make test` twice, it doesn't do anything the
second time. It only performs the steps that need performing.

**GOTCHA:** The command lines in a Makefile must be indented with a
single tab. Spaces won't do, even though they may look the same in a
text editor. In its default setup, emacs displays tabs as ^T. With your file named as **Makefile**, emacs will recognize that a tab should be inserted when you press tab even if typically tabs are translated into spaces for your source files.

## 2.0 Dumping memory in gdb

> **NOTE: Do this on your own before working with your partner**

Here is a little program that fills up some memory in a peculiar way,
and prints out the contents one byte at time. It consists of two .c
files, **poly.c** and **dump.c**. Copy them into a directory, and make a
Makefile to automate compiling them into an executable called **poly**.

***Tip:*** If you make the executable (*poly*) the first target in the
Makefile, you can compile by just typing `make` (that is, without typing
the target on the command line). By default, `make` compiles the first
target in the Makefile.

``` c
    //
    // poly.c
    //

    typedef union {
      unsigned char ccc[8];
      short sss[4];
      int iii[2];
      float fff[2];
      double ddd;
    } Poly;

    extern void dump_memory(void *, int);

    int main() {
      int i;
      Poly rawdata[6];

      for (i = 0; i < 8; i++) rawdata[0].ccc[i] = 'a' + i;
      for (i = 0; i < 8; i++) rawdata[1].ccc[i] = 42 + i;
      for (i = 0; i < 4; i++) rawdata[2].sss[i] = 5280 + i;
      for (i = 0; i < 2; i++) rawdata[3].iii[i] = 'A' + i;
      rawdata[4].fff[0] = 6.022e+23;
      rawdata[4].fff[1] = 2.9979245833e+8 ;
      rawdata[5].ddd = 3.14159265358979323846264;

      dump_memory(rawdata, sizeof(rawdata));

      return 0;
    }
```

``` c
	//
	// dump.c
	//

	void dump_memory(void *p, int len)
	{
	  int i;

	  for (i = 0; i < len; i++) {
		printf("%8p: %02x\n", p + i, *(unsigned char *)(p + i));
	  }
	}
```

### 2.1 unions

The *union* declaration in **poly.c** says that all the elements in a
*Poly* occupy the same memory location. In other words, they overlap in
memory. Whenever you refer to an element of a *Poly*, like
*rawdata[0].ddd*, the type of the element determines how the memory is
interpreted. The size of a union (number of bytes it occupies) is the
size of its longest element.

Notice that *rawdata* is an array in which each element is a *Poly*. So,
*rawdata[0]* means "the first *Poly* in that array."

Several of the elements of *Poly* are themselves arrays. The purpose of
defining the union in this way is so you can say, "Let's look at this
memory as an array of 8 *char*s, and then let's look at it as an array
of 2 *int*s," and so on.

### 2.2 void pointers and casts

The first argument to *dump_memory()* is a "void pointer". This means
that it's a pointer, but C doesn't know what type of data it points to.
If you try to dereference a void pointer without telling the C compiler
the format in which to interpret the data, the C compiler will give you
an error message.

To tell the C compiler how to interpret the data that a void pointer
points to, you must use a "cast". A cast is a type override: it tells
the C compiler that regardless of what type a variable is declared as,
the C compiler should generate code that interprets the data in that
variable's memory location as the specified type.

The syntax for a cast is: *(type)expression*. That is, put the type in
parentheses before the expression whose type you want to override. For
example, *(int)f* would mean to treat *f* as if it were declared as an
*int*, even if *f* was declared as something else.

The cast in **dump.c** is somewhat complicated, but you'll need to
understand it in order to do this lab. First, notice that *p* is
declared as a void pointer. Adding an integer to a void pointer yields
another void pointer, so the type of the expression *(p + i)* is also
void pointer. That expression is then cast to be a pointer to
*unsigned char*. And finally, the asterisk at the very beginning of the
whole expression dereferences this pointer. In summary, the whole
expression means "treat *p + i* as a pointer to an *unsigned char*, and
get that character."

### 2.3 The x command in gdb

Once you've got it compiled, load poly into gdb, get the program to
stop at the line in *main()* that calls *dump\_memory()*, and type
`x/c rawdata`. The *x* means "examine memory", and the *c* means
character". This is what you should see:

``` gdb
	(gdb) x/c rawdata
	0xbff63290:     97 'a'
```

At left is the address (in hex) of the first byte of *rawdata*. At right
is the contents of first byte of the *rawdata* array. It's a 97, which
is the [ASCII code](http://asciichart.com/) for the letter *a*. If you
look at **poly.c**, that should make sense.

Next, hit the Enter key over and over again. gdb will show the
contents of consecutive bytes of memory. Outputting the contents of
memory in sequence like this is called "dumping memory".

Now try this command: `x/bx rawdata`. You should see:

``` gdb
	(gdb) x/bx rawdata
	0xbff63290:     0x61
```

That's the same address as before, and the same byte, but this time
shown in hexadecimal. The letters after the slash mean: show one
byte at a time, in hexadecimal. Hit Enter a few times to see the
next few bytes in hexadecimal.

Type `help x` to see a list of all the formats in which the *x* command
can print.

Next, try these seven commands, each time followed by hitting Enter a
bunch of times. Notice by the way the address changes, how long each
little chunk of memory is.

``` gdb
	x/wx rawdata
	x/bt rawdata
	x/wt rawdata
	x/bd rawdata
	x/hd rawdata
	x/wf rawdata
	x/gf rawdata
```

You should understand what each command is outputting and why. You
should be able to find all of the pieces of data written to memory in
**poly.c** in the appropriately formatted output from *x*. If you're not
sure, ask your Lab Instructor, partner, or other fellow student.

Lastly, type `x/wf rawdata[4]`. You'll see an error message, like this:

``` gdb
	(gdb) x/wf rawdata[4]
	Value can't be converted to integer.
```

The problem is, *x* interprets whatever number you give it as an
address. In C, the expression *rawdata[4]* means the *contents* of the
fifth element of *rawdata*. The expression *rawdata* by itself means the
*address* of the first element of the array.

To start examining memory at index 4 into *rawdata*, you need to use the
*&* operator, which means "address of" in C, like this:

``` gdb
	(gdb) x/wf &rawdata[4]
	0x8049780:    6.02200013e+23
```

## 3.0 Write your own memory-dump program

> **NOTE: Work with your partner on this section. You will all have your own, initial versions of Makefile, poly.c, and dump.c. Compare them and work together on the identical, final versions you will each hand in.**

Now you're going to write your own C code to dump memory in multiple
formats.

### 3.1 Formats

First, read about *printf*. In particular, learn about the formats
generated by these characters:

``` c
	%d %0hd %ld %0x %c %s %p %-f %+e
```

in the format string of a *printf* invocation. Wikipedia provides a good
reference:
[http://en.wikipedia.org/wiki/Printf](http://en.wikipedia.org/wiki/Printf).
You should also understand what these do:

``` c
%10d %08x %10u %10c %10s %10.2f %10eg
```

### 3.2 Extending *dump.c*

**Your assignment:** Modify the *dump_memory* function in **dump.c** to
print the contents of memory simultaneously as char, short, int, float,
and double. The output of **poly** should then look like this:

``` bash
	address  char hexCh short     integer         float      doubleFloat
	0x080498a0  a 0x61 +25185 +1684234849 +1.677800e+22   +8.540883e+194
	0x080498a1  b 0x62
	0x080498a2  c 0x63 +25699
	0x080498a3  d 0x64
	0x080498a4  e 0x65 +26213 +1751606885 +4.371022e+24
	0x080498a5  f 0x66
	0x080498a6  g 0x67 +26727
	0x080498a7  h 0x68
	0x080498a8  * 0x2a +11050  +757869354 +9.786652e-12    +9.159988e-72
	0x080498a9  + 0x2b
	0x080498aa  , 0x2c +11564
	0x080498ab  - 0x2d
	0x080498ac  . 0x2e +12078  +825241390 +2.563819e-09
	0x080498ad  / 0x2f
	0x080498ae  0 0x30 +12592
	0x080498af  1 0x31
	0x080498b0  ? 0xa0  +5280  +346100896 +1.626498e-26    +2.901917e-209
	0x080498b1  ? 0x14
	0x080498b2  ? 0xa1  +5281
	0x080498b3  ? 0x14
	0x080498b4  ? 0xa2  +5282  +346231970 +1.646693e-26
	0x080498b5  ? 0x14
	0x080498b6  ? 0xa3  +5283
	0x080498b7  ? 0x14
	0x080498b8  A 0x41    +65         +65 +9.108440e-44    +1.400517e-312
	0x080498b9  ? 0x00
	0x080498ba  ? 0x00     +0
	0x080498bb  ? 0x00
	0x080498bc  B 0x42    +66         +66 +9.248570e-44
	0x080498bd  ? 0x00
	0x080498be  ? 0x00     +0
	0x080498bf  ? 0x00
	0x080498c0  ? 0xa8  +2728 +1727990440 +6.022000e+23    +4.074557e+65
	0x080498c1  ? 0x0a
	0x080498c2  ? 0xff +26367
	0x080498c3  f 0x66
	0x080498c4  ? 0xc2  -3134 +1301214146 +2.997924e+08
	0x080498c5  ? 0xf3
	0x080498c6  ? 0x8e +19854
	0x080498c7  M 0x4d
	0x080498c8  ? 0x18 +11544 +1413754136 +3.370281e+12    +3.141593e+00
	0x080498c9  - 0x2d
	0x080498ca  D 0x44 +21572
	0x080498cb  T 0x54
	0x080498cc  ? 0xfb  +8699 +1074340347 +2.142699e+00
	0x080498cd  ! 0x21
	0x080498ce  ? 0x09 +16393
	0x080498cf  @ 0x40
```
The addresses and some other details might be different on your machine,
but try to faithfully duplicate the format in the example above. Assume
that char, short, integer, float, and double have 8, 16, 32 ,32, and 64
bits, respectively.

### 3.3 Alignment

Notice that not every data type gets shown at every memory address. The
reason is that compilers normally store data where it is properly
"aligned" in memory, so the processor can access it efficiently. A
two-byte piece of data, like a *short*, is always stored so its first
byte is at an even memory address. A four-byte piece of data, like an
*int*, is always stored at a memory address that is divisible by four.

### 3.4 Unprintable characters

The DEL character (127), characters with codes less than 32, and
characters with codes greater than 127 are not printable. These are
called *control characters*, because they "control" the terminal rather
than containing viewable text. As in the dump above, display control
characters as a question mark.

###4.0 Turning in your work

**REMEMBER**, you are working with your team/partner in this lab, so:

* Your team will create the code files together.
* Each teammate will submit exactly the same code files.
* Each teammate will submit their INDIVIDUAL report.

The submission deadline is before lab on Thursday (by 5:00pm) and
before lab on Friday, (by 9:00am and 12:15pm, respectively).
Submit your work by adding a directory Lab3 to the github repository you
created for submissions. This directory should contain:

* Makefile for *poly*
* poly.c
* dump.c
* report.txt

### 4.1 How this assignment will be scored:

1.  Lab Report (report.txt) **[EACH PARTNER SUBMITS OWN, UNIQUE
    VERSION.]**
    -   Properly formatted including name [2]:
    -   Results [3]:
    -   Difficulties [5]:
    -   What did you learn [5]:
    -   **SUB-TOTAL [15]:**

2.  All files to compile *poly*: (Makefile, poly.c, dump.c) **[EXACTLY
    THE SAME FILES FOR EVERY PARTNER ON THE TEAM.]**
    -   Heading Comment Block (with Partners clearly listed) and
        Comments in all 3 files [10]:
    -   Makefile successfully compiles *poly* [15]:
         **This means:** We should be able to download your code, type `make`, see everything compile, and type `./poly` to run your program.
    -   Compiled executable performs exactly as required [60]:
    -   **NOTE:** If your Makefile does not work, we will make a minimal
        effort to compile your poly.c + dump.c. However, if we are
        unsuccessful, your score will likely be little more than 10 out of 85
        for this section.
    -   **SUB-TOTAL [85]:**

3.  **Lab Assignment 3 TOTAL [100]:**

### Lab report details

Using your preferred plain-text editor, make a short (page or so) lab
report in a file called **report.txt** containing the following:

1.  Your name and username **AND** your partner(s) name(s) and
    usernames(s) (at the very top, so it's easy to find).
2.  Results: What did you accomplish? What worked, and what didn't?
3.  The difficulties that arose (if any) and how you overcame them.
    (Here's where you can brag about your cleverness.) If you were
    unable to overcome a difficulty, tell us what the obstacle was.
4.  Tell at least one thing that you learned. You should be able to look
    back at your lab reports later (like when studying for exams) and
    get a nice list of the main things you learned (hint, hint). Or, if
    you didn't learn anything, say so, and tell what the problem is. If
    you aren't learning at any point in the course, we want to know so
    that so we can meet your needs and improve the course.

Remember to commit and push your work!

### 4.2 What to turn in

All files created for this lab: Makefile (for *poly*), poly.c, dump.c,
report.txt. **REMEMBER**, every partner turns in every file. Code files are
identical, Report is done by each partner individually.
