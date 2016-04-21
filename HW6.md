The last lab experiment of the semester is a game design project.    One of the places where students burn a lot of time is in developing the graphics.  In this homework you will use an LCD simulator to replicate your graphics display from Lab 7.  The class repo contains a directory HW6 with a skeleton pong game.  You are to modify this to

 0.  Accept two command line arguments -- an orientation "PORTRAIT" or "LANDSCAPE" and a file (see 1)
 1.  Read GYRO coordinates from a text file (one line per x,y,z).
 2.  Display these on the screen
 3.  Every time the 'n' key  is pressed, you should display a new set of coordinates

We have been told that one of the modes (portrait or landscape) is wrong (coordinates are flipped).  You should determine if this is true,  and if so fix the problem.

The LCD screens in lab have changed since previous semesters.  Although the simulator core has been patched to reflect the change in pixel color bit order, it has not been thoroughly tested.   Be prepared to diagnose and fix any color issues that might arise.

You will need to include your test data with your solution.