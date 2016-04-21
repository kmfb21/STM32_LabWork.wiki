Consider the following C program fragments

    foo.c
          #include <foo.h>

    bar.c 
          #include <foo.h>
          #include <bar.h>

    main.c 
          #include <bar.h>

1.   Draw a dependency graph if a.out is to be built from these three files (include intermediate .o files)
2.  Write make dependency rules for foo.o, bar.o, main.o, and a.out