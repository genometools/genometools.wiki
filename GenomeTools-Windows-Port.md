* let's target MinGW for now (easier than Visual Studio)
* to port using Debian/Ubuntu install cross-compiler package `gcc-mingw-w64` (`sudo apt-get install gcc-mingw-w64`)
* on Debian/Ubuntu call `scripts/build_windows.sh` to build GenomeTools for Windows
* we use the define `_WIN32` for Windows specific code
* we focus on UNIX, therefore use:
```
#ifndef _WIN32
/* UNIX specific code */
#else
/* Windows specific code */
#endif
```
and not the other way around.

* most compatibility stuff should go into the compatibility module `core/compat.[ch]`

### Open issues

* grep
* pipe
* processes
* progressbar
* signals
* timer
* flock