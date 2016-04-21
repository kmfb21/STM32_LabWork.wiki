# Basic Tools 

## Overview

This first lab will be self-paced  -- you do not need to attend the scheduled lab session the first week of classes.  Your report is due at the beginning of your lab session in week 2.

Welcome to C335 Lab! We are happy to have you. Here are the main goals for this lab. 
* understand the lab policies 
* get the submission repository set up on your workstation
* familiarize yourself with some the tools needed for this course: the Bash Shell, Emacs, and C programming
* compile and run the "Hello, World!" program on your machine
* work with a partner to make your "Goodbye, World!" program and familiarize yourself with git

## 1 Setting up your Repositories

### 1.1 Setting up an SSH Key

To set up an SSH key, follow the directions at [The Github SSH Key Generation Tutorial](https://help.github.com/articles/generating-ssh-keys). Leave all password fields blank.

Note: when executing command "ssh -T git@github.com" from the tutorial, make sure you're using "ssh -T git@github.iu.edu".

### 1.2 Making Your Own Repository

   * Create a private repository on IU github called **c335-submissions**. There are many tutorials on the web about using git -- for now you need to know how to clone a repository, add files, commit them, and push them. Add  **mkschleg**, **kebley**, **aparnand**, **cojthack**, **jlpusate**, **irbrown**, **galexeev**, and **zsulliva** as collaborators.
   * Create a directory on your computer called **Lab1**. All files for this lab should go in this directory. 

## 2 The Tools/Practice

### 2.1 Unix Shell

A shell is a program that offers a command line interface to run your
programs as well as many that come with the operating system. Now
you're going to get familiar with bash, the most commonly used Unix
shell.

   * In a web browser, go to the [UNIX Tutorial for Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix).
   * In the Terminal window, do the commands in the first five sections of the tutorial. If you already have experience with the Unix shell, you do not have to do commands that you are quite familiar with, but you should still look through this tutorial to spot any commands or command options that you may not be familiar with. In any case, note these three things:
   * Don't type parenthetical remarks, like (short for list).
   * In Tutorial Two, to get science.txt, do not use the cp command in the tutorial, which refers to a file system somewhere in England that is inaccessible to us. Instead, type this command (or paste it):

``` bash
curl https://www.cs.indiana.edu/classes/c335-geobrown/lab1/science.txt > /tmp/science.txt
```

You should freely indulge your curiosity while doing the tutorial. Try
running a command differently than it says. If you have a hypothesis
about what something does, and you're not sure, try it out. Or even
try the man command.


### 2.2 Editor

To program in C, or most any other language, you'll need a plain-text
editor. The two commonly used plain-text editors available in almost
all Unix systems are emacs and vi (and vi's more modern cousin
vim). We're only going to show you emacs. It is tremendously powerful
and customizable and the most commonly used key bindings in emacs are
common in other contexts. But feel free to try out other text editors
as well and then decide which you prefer to use. Whatever you use
should have some support for C. Avoid minimalist editors such as pico
and nano.

If you are already familiar with emacs, you can move on to the next
part quickly. But do keep in mind the last paragraph of this part and
take the opportunity to learn something new about emacs. For example,
having a shell running in an emacs window can be a real time
saver. You can use emacs help to learn how to do that.

Start emacs with the emacs command in a terminal window. In the emacs window that appears, hit Ctrl-h followed by t (or select Emacs Tutorial from the Help menu). A tutorial buffer will appear. The whole tutorial is recommended, but it starts with the most important operations. In addition to, or instead of finishing, the tutorial, look at the emacs basics file linked on the course home page.(http://mally.stanford.edu/~sr/computing/emacs.html) It's pretty handy if you forget stuff.You should try out all the commands on this page in some way or another (except maybe the keyboard macro commands at the end, though they are as the page says very handy sometimes).

If you get confused, don't worry, that's normal. Keep going. Emacs is
great, but it's hard to learn at first. (So is vi.) Ask for help if
you get totally stuck. You can always exit emacs by typing Ctrl-x
Ctrl-c and then start over.

There is nothing to turn in for this part of this week's lab
assignment: you're on the honor system to get familiar with
emacs. Otherwise, you'll be wasting time later in the semester when
there are more important things to be learning.

**A final word that applies to emacs, Unix, C, and so many other
  powerful tools computer scientists use: never stop learning them!
  Learn enough to get started doing something with them, and then
  start using them. But you will become increasingly efficient if you
  periodically take the time to learn more of the vast array of
  features they offer.**

## 3 C programming

### 3.1 Hello World  
In this section of the lab assignment you will
write, compile, and run a simple C program. Additionally, you will
learn how to control its process from the shell.

In a file named hello.c, write a C program that prints "Hello, world"
(and then starts a new line), every three seconds, forever, or rather
until it is killed.

You can use an infinite while or for loop (with syntax similar to
Java) to loop forever. For the three second delay, use the function
call **sleep(3)**. This function lives in the system unistd.h module,
which of course you need to include at the start of the program.

You can use a command sequence such as the following to build and run
your code.

``` bash
$ gcc -o hello hello.c
$ ./hello
hello world
$
```

When you have successfully compiled and run your program, you will
find that until you kill the hello program process it is a real pain
trying to use the same terminal window for anything else. Closing the
terminal window and opening another would solve the problem, but there
are times you don't want to do that because you don't want to loose
things like the command history and current directory associated with
the terminal. So use this opportunity to practice using the shell
commands introduced in the Unix class notes to put the process in the
background, find out its process id, and kill it. Also try using the
**&** command suffix to start it in the background to begin with.

#### 2.3.2 Push Completed Program

Push the program to git using the following commands:

~~~
git add Lab1
git commit -m 'your comments here'
git push origin master
~~~

## 3 Icebreaker Assignment

Find someone in the class that you do not know and partner up with them. Your goal is create the most ridiculous version of the "Hello, World!" program as possible. Your boss is making you upset and you have decided to play a practical joke on him. The only requirement is that it still writes "Hello, World!" every 3 seconds. (For example, you could write a program that writes files to your desktop while printing "Hello, World!" to the console.)

Once complete, push to git.

## 4 Learning Git

As with most of the tools we use in this class, git can either be a great help or a source of sorrow. One of the most important things you can learn is how to go back to a previous version of your code. Look up how to use the following commands **git log** and **git checkout**. [Here](http://githowto.com/aliases) is also a really good tutorial about aliases (also a good guide as to how to make sense of **git log**). There is a lot of documentation about git online. Feel free to take advantage of these many resources. Try and retrieve the "good" version of your "Hello, World!" program. There is a positive correlation between your happiness and your knowledge of git. 

We also recommend looking up **git stash** and understanding it's functionality, as well as setting up a **.gitignore** file so that certain types of files won't be added to your repository.
 

## 5 Lab Report

Using your preferred plain-text editor, make a short (page or so) lab report in a file called report.txt containing the following:

   * Your name and username (at the very top, so it's easy to find).
   * Results: What did you accomplish? What worked, and what didn't?
   * The difficulties that arose (if any) and how you overcame them. (Here's where you can brag about your cleverness.) If you were unable to overcome a difficulty, tell us what the obstacle was.
   * Tell at least one thing that you learned. You should be able to look back at your lab reports later (like when studying for exams) and get a nice list of the main things you learned (hint, hint). Or, if you didn't learn anything, say so, and tell what the problem is. If you aren't learning at any point in the course, we want to know so that so we can meet your needs and improve the course.

## Assignment Scoring: [100 Points Total]

###Completed Lab report submitted to your repository [100 points]


**Deadlines are firm since the next lab often builds on the last one and may include discussion of solutions for the last lab.**

