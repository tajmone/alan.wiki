# Compiling Alan Under Windows via MSYS2

Now the Alan project offers Makefiles for MSYS2 (Mingw). See my issue on this:

- https://bitbucket.org/alanif/alan/issues/2/add-msys2-support

I've managed to successfully build Alan via MSYS under Win10 x64:

- [x]  `alan.exe`
- [x]  `arun.exe`
- [x]  `winalan.exe`
- [ ]  `winarun.exe` (failed to build)

Here are some notes on how it was done, and the current limitations. For more details, refer to my issue and pull requests:

- https://bitbucket.org/tajmone/alan/src/msys2-support/
- https://github.com/tajmone/alan/tree/msys2-support

> **WIP NOTE** — This page is still pretty much a draft under construction.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Why MSYS2?](#why-msys2)
- [Using MinGW 32 Under MSYS2 x64](#using-mingw-32-under-msys2-x64)
- [Buidling Alan](#buidling-alan)
    - [Compiling ARun](#compiling-arun)
- [Notes on Build Errors](#notes-on-build-errors)
    - [Missing MinGW32 Windres](#missing-mingw32-windres)
- [Problems Compiling WinArun](#problems-compiling-winarun)
    - [Missing glk.h](#missing-glkh)
    - [glkterm](#glkterm)
    - [curses](#curses)
    - [Others](#others)
- [Missing Dependencies](#missing-dependencies)
    - [CGreen](#cgreen)
        - [Porting the Cygwin Script to MSYS2](#porting-the-cygwin-script-to-msys2)

<!-- /MarkdownTOC -->

-----

# Why MSYS2?

Using MSYS2 instead of Cygwin has various benefits — indeed, MSYS2 was conceived as an improvement of Cygwin, and its based on Cygwin. Besides, it would be good if the Alan project natively supported building with MSYS2. 

MSYS2 already ships with many of the tools mentioned in the Cygwin [`SETUP`][SETUP] instructions: GCC, mingw-runtime, GDB, make, mintty. So there is no need to install them separately.

# Using MinGW 32 Under MSYS2 x64

Alan needs to be compiled for 32 bits.

One of the things that most confused me when I first installed MSYS2 was the 32-bit vs 64-bit architecture issue. Unfortunately, the [MSYS2 Wiki] is not very clear on this point.

Basically, if you have a x64 machine you _should_ install MSYS2 for 64 bits (no need to install both MSYS2 x32 and x64, although you could do so), and then you'll need to manually install the MinGW 32 bit toolchain by yourself. MSYS2 x64 only provides the MinGW 64 bit toolchain, which _doesn't_ support cross-compiling to 32 bit (via `-m32`) — in theory, there is the `mingw-w64-cross-toolchain`, but in practice it's of limited use because there are no library packages for it.

So, to install MinGW 32-bit under __MSYS2 x64__, open the __msys2__ shell and type:

    pacman -S mingw-w64-i686-toolchain

After installation, you'll be able to open the __mingw32__ shell (of MSYS2) and use GCC to compile to 32 bits.

> **NOTE** — For more info on the different shells/subsystems of MSYS2 (i.e. __msys2__, __mingw64__ and __mingw32__), see the [Subsystems] section in the [MSYS2 Introduction] at MSYS2 Wiki.

# Buidling Alan

After applying all the changes proposed in my branch, open the MSYS2 mingw32 shell, CD to repository root and type:

    make CGREEN=no 

You'll find all the compiled binaries in the `bin/` folder:

- `winalan.exe`
- `arun.exe`
- `alan.exe`


For more information on how to port Cygwin scripts and packages to MSYS2, and regarding the differences between the two systems, refer to the MSYS2 Wiki:

- [How does MSYS2 differ from Cygwin]
- [Porting]
- [Creating Packages]

## Compiling ARun

To build only the ARun interpreter, open the MSYS2 mingw32 shell, CD to `interpreter/` and type:

    make CGREEN=no 

You'll find the `arun.exe` in the same folder soon after, plus a copy in the root `bin/` folder.

# Notes on Build Errors

Here's a list of errors I've encountered with MYSY2, and the fixes I've found (if any).

## Missing MinGW32 Windres

When building the whole project I got an error for a missing `i686-w64-mingw32-windres` tool:

    i686-w64-mingw32-windres alan.rc -O coff -o alan.res
    make[1]: i686-w64-mingw32-windres: Command not found
    make[1]: *** [Makefile.Mingw:63: alan.res] Error 127

Under MSYS `i686-w64-mingw32-windres` is called just `windres`. This was easily resovlved by changing the custom `Makefile.Mingw`:

```makefile
WINDRES = windres
```


# Problems Compiling WinArun

I haven't manged to build WinArun, due to various errors and missing dependencies. Here are some notes...

## Missing glk.h

Running `make CGREEN=no` still gave me an error of a missing "`glk.h`" header:

```
gcc   -funsigned-char -g -Wall -I/glkterm -DHAVE_GLK -DBUILD=   -MMD -o .glkarun/glkstart.o -c glkstart.c
glkstart.c:21:10: fatal error: glk.h: No such file or directory
 #include "glk.h"
          ^~~~~~~
```

Not sure why I get this error, but most binary files compile all the same, so it's affecting only compilation of WinArun.

By dropping the Glk headers into `interpreter/` the error goes away — but that's definitely not the way it was meant to be setup. The Glk headers can be found here:

- https://eblong.com/zarf/glk/

## glkterm

Even with the Glk headers in place I got an error regarding missing glkterm:

```
C:/tools/msys64/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.4.0/../../../../i686-w64-mingw32/bin/ld.exe: cannot find -lglkterm
```

I'm not sure how this can be fixed, but you can find glkterm here:

- https://github.com/erkyrath/glkterm

I couldn't get it to compile at all under MSYS2, so I guess the problem is that you need to build and install this library.

## curses

I also got errors regarding curses:

```
C:/tools/msys64/mingw32/bin/../lib/gcc/i686-w64-mingw32/7.4.0/../../../../i686-w64-mingw32/bin/ld.exe: cannot find -lcurses
collect2.exe: error: ld returned 1 exit status
```

This can be fixed by editing the `interpreter/Makefile.Mingw` and telling MinGW to use ncurses instead.:

```makefile
# CURSESLIB = -lcurses
CURSESLIB = -lncurses
```


## Others

There are also some


# Missing Dependencies


## CGreen

Currently, there is no CGreen package for MSYS2, so installing it will require some manual efforts.

See the following issues for some guidelines on how to set up CGreen under Windows (so far, no one seems to have successfully installed it, but partial results were achieved):

- https://github.com/cgreen-devs/cgreen/issues/188
- https://github.com/cgreen-devs/cgreen/issues/131

Otherwise, failing to install it, you can always build Alan without using CGreen tests, by excluding it from the make process via:

```
make CGREEN=no
```

### Porting the Cygwin Script to MSYS2

As mentioned in the Alan setup instructions, there's a **cgreen-cygport** script to install CGreen under Cygwin:

- https://github.com/cgreen-devs/cgreen-cygport 

The ideal solution would be to adapt this to work under MSYS2, or even better to create an MSYS2 pacman package for CGreen.

For more information on how to port Cygwin scripts and packages to MSYS2, and regarding the differences between the two systems, refer to the [MSYS2 Wiki]:

- [How does MSYS2 differ from Cygwin]
- [Porting]
- [Creating Packages]


<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

<!-- 3rd party tools -->

[WSL]: https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux

[MSYS2]: https://www.msys2.org/ "Visit MSYS2 website"

[Cygwin]: https://www.cygwin.com/ "Visit Cygwin website"

[mintty]: https://mintty.github.io/

[Git for Windows]: https://gitforwindows.org/

<!-- WSL references -->

[WSL Documentation]: https://docs.microsoft.com/en-us/windows/wsl/about "Windows Subsystem for Linux Documentation at Microsoft Docs"
[Wikipedia » WSL]: https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux
[Fun with the Windows Subsystem for Linux]: https://blogs.windows.com/buildingapps/2016/07/22/fun-with-the-windows-subsystem-for-linux/
[WSL File System Support]: https://blogs.msdn.microsoft.com/wsl/2016/06/15/wsl-file-system-support/ "Read article on MSDN Developer Blog"
[WSL interoperability with Windows]: https://docs.microsoft.com/en-us/windows/wsl/interop "Read article at Microsoft Docs"

<!-- Issues -->

[Issue #188]: https://github.com/cgreen-devs/cgreen/issues/188

<!-- Alan Issues/PRs -->

[Issue #2]: https://bitbucket.org/alanif/alan/issues/2/add-msys2-support
[PR #2]: https://bitbucket.org/alanif/alan/pull-requests/2/msys2-support/diff


<!-- MSYS2 Wiki -->

[MSYS2 Wiki]: https://github.com/msys2/msys2/wiki "Visit the MSYS2 Wiki"
[Creating Packages]: https://github.com/msys2/msys2/wiki/Creating-packages "Read the full page at MSYS2 Wiki"
[How does MSYS2 differ from Cygwin]: https://github.com/msys2/msys2/wiki/How-does-MSYS2-differ-from-Cygwin "Read the full page at MSYS2 Wiki"
[MSYS2 Introduction]: https://github.com/msys2/msys2/wiki/MSYS2-introduction "Read the full page at MSYS2 Wiki"
[Porting]: https://github.com/msys2/msys2/wiki/Porting "Read the full page at MSYS2 Wiki"
[Subsystems]: https://github.com/msys2/msys2/wiki/MSYS2-introduction#subsystems "Read the full page at MSYS2 Wiki"

<!-- repo files -->

[SETUP]: ../blob/master/SETUP "View file"
[alan.readme]: ../blob/master/alan.readme "View file"
[alan.readme.linux]: ../blob/master/alan.readme.linux "View file"
[alan.readme.macosx]: ../blob/master/alan.readme.macosx "View file"
[alan.readme.windows]: ../blob/master/alan.readme.windows "View file"



<!-- EOF -->