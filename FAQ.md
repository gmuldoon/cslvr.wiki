## 1. 
ISSUE:
*** -------------------------------------------------------------------------
*** Error: Unable to successfully call PETSc function 'KSPSolve'.
*** Reason: PETSc error code is: 76.
*** Where: This error was encountered inside /build/buildd/dolfin-1.4.0+dfsg/dolfin/la/PETScLUSolver.cpp.
*** Process: unknown

SOLUTION:
Out of memory: run in parallel or on a computer with more memory

## 2. 
ISSUE:
ImportError: libdolfin.so.1.6: cannot open shared object file: No such file or directory

SOLUTION:
- Make sure $PATH is as above

## 3. 
ISSUE:
execvp error on file data_assimilation.py (No such file or directory)

SOLUTION:
- Did you remember the “python” command in your execution command?

## 4. 
ISSUE:
When installing pyipopt
In file included from src/callback.c:36:0:
src/hook.h:5:29: fatal error: IpStdCInterface.h: No such file or directory

SOLUTION:
Did you sudo make install ipopt first?

## 5. 
ISSUE:
===================================================================================
=   BAD TERMINATION OF ONE OF YOUR APPLICATION PROCESSES
=   PID 11885 RUNNING AT f6746f026481
=   EXIT CODE: 7
=   CLEANING UP REMAINING PROCESSES
=   YOU CAN IGNORE THE BELOW CLEANUP MESSAGES
===================================================================================
YOUR APPLICATION TERMINATED WITH THE EXIT STRING: Bus error (signal 7)
This typically refers to a problem with your application.
Please see the FAQ page for debugging suggestions


SOLUTION: It doesn’t like the number of processors, most likely. It doesn’t seem to play nicely with 16. 12 does better in most cases. 8 seems to be most reliable.

Note: 12 is also quicker than 16 even in the first few stages.

## 6. 
ISSUE:
[PyIPOPT] Ipopt will use Hessian approximation.

[PyIPOPT] Problem created
Error loading HSL dynamic library libhsl.so: libhsl.so: cannot open shared object file: No such file or directory
This executable was not compiled with the HSL routine you specified.
You need to compile the HSL dynamic library to use deferred loading of the linear solver.
Abort...

SOLUTION: libhsl has the wrong name.
> sudo chmod a+w /usr/local/lib
> ln -s /usr/local/lib/libcoinhsl.so /usr/local/lib/libhsl.so
> 

## 7. 
ISSUE: Input Error: Incorrect objective type

SOLUTION: This is a problem with Metis. Unsure what exactly.
> cd cslvr/cslvr
> grep -r metis .
Everywhere metis appears, change it to ‘amd’

## 8. 
ISSUE: Not advancing past 
::: solving hydrostatic pressure :::
::: vertically integrating function :::
Process 0: Solving linear variational problem.

SOLUTION:
Check the permissions on all relevant files and directories, including cslvr, cslvr/cslvr scripts, run and dump directories.