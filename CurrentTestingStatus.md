
# SYMPHONY Testing Status (Version 5.2.0)


## Sequential configurations that build and pass unit test

| Compiler | Operating System | Architecture | Comments |
|----------|------------------|--------------|----------|
| gcc 4.* | LINUX | x86 | |
| gcc 3.4 | CYGWIN (w/ autotools) | Win32 |  |
| gcc 4.2 | CYGWIN (w/ autotools) | Win32 |  |
| gcc 4.3 | CYGWIN (w/ autotools) | Win32 |  |
| gcc 4.2 | MSys/MinGW | Win32 | |
| MSVC++ Version 9 | Windows XP (MSVC++ IDE) | Win32 | |
| MSVC++ Version 9 | MSys (w/ autotools) | Win32 | |
| MSVC++ Version 9 | CYGWIN (w/ autotools) | Win32 | |
| Intel icl10 | Windows XP | Win32 | |
| gcc 4.0 | Mac OSX | PowerPC | |
| gcc 4.0 | Mac OSX | x86 | |
| gcc 4.1 | Solaris | x86 | |
| sunpro 5.8 | Solaris | x86 | |


## Shared memory parallel (OpenMP) configurations that build and pass unit test

Builds and passes unit test with gcc version 4.3 on LINUX (versions of GCC before 4.2 do not support OpenMP and cannot be used to
build a shared-memory version of SYMPHONY)


## Distributed memory parallel (PVM) configurations that build and pass unit test

| Compiler | Operating System | Architecture |
|----------|------------------|--------------|
| gcc 4.3 | LINUX | x86 |


## Testing Status of Applications

 * MATCH (matching): Tested, but not very extensively.
 * MPP (mixed postman problem): Tested, but not very extensively.
 * VRP (vehicle routing problem): Well tested.
 * CNRP (capacitates network routing problem): Well tested.
 * MCKP (multi criteria knapsack problem): Well tested.
 * SPP (set partitioning problem): Tested, but not very extensively.
 * SPP+CUTS (set partitioning problem with cutting planes): Tested, but not very extensively.



