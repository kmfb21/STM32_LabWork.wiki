Consider the following structure

    struct foo { 
                  short x;
                  int   y;
                  int   z;
     } bar[2];

1.  If p is a pointer to bar, what offset must the compiler generate to access  bar[1].z ?

2.  If r0 contains p, what instruction should be used to load bar[1].y into r1 ?