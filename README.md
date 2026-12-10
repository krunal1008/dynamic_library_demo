# dynamic_library_demo

3. Dynamic library (.so) – practical example
Now let's create the same library as a shared library.

You can reuse the mymath.c, mymath.h, and main.c files.

Step 1: Compile using position-independent code
gcc -fPIC -c mymath.c -o mymath.o


What is -fPIC?

PIC means Position Independent Code.

It generates code that can be loaded at different memory addresses, which is important for shared libraries.

Step 2: Create the shared library
gcc -shared -o libmymath.so mymath.o


Now you have:
libmymath.so


Step 3: Link your application
gcc main.c -L. -lmymath -o app


Step 4: Run the application

Simply executing this may fail:
./app


Why?

Because Linux's dynamic linker may not know where your libmymath.so is located.

For this local experiment, run:
LD_LIBRARY_PATH=. ./app


Output:
Addition = 30
Subtraction = 10
