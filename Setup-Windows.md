
Guidelines on how to setup MS Windows OS to build Alan.

> **WIP NOTE** — This page is still pretty much a draft under construction.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
- [Cygwin](#cygwin)
    - [CGreen](#cgreen)
    - [AnsiCon](#ansicon)
    - [CVS](#cvs)
- [MSYS2](#msys2)
    - [Using MinGW 32 Under MSYS2 x64](#using-mingw-32-under-msys2-x64)
    - [Adapting Cygwin Makefiles](#adapting-cygwin-makefiles)
    - [CGreen](#cgreen-1)
- [WSL](#wsl)
    - [WSL References](#wsl-references)

<!-- /MarkdownTOC -->

-----

# Introduction

The Alan project is currently designed to support building with [Cygwin] only, but I'm trying to make it work also with [MSYS2].

Overall, setting up Windows for the Alan project, with all the third party tools, requires some complicate steps, partly due to the requirements of some very old third party tools, and partly to the lack of clear setup guidelines in the project.

Although it might be reasonable to expect that contributors to Alan (which is a programming language) would have enough skills and experience to deal with such problems, on the other hand easier access to the project would incentivate active contributions in various areas of the project, or building third party tools which might require accessing part of its source code.


-------------------------------------------------------------------------------

# Cygwin

In the [`SETUP`][SETUP] file we read:

> install cygwin, ensure you have selected xemacs/emacs, cvs, gcc, mingw-runtime, gdb, make. I also use [mintty] as a replacement for the Windows Command window.


## CGreen

To install CGreen under Cygwin, use the cgreen-cygport script:

- https://github.com/cgreen-devs/cgreen-cygport 

## AnsiCon

- http://adoxa.altervista.org/ansicon/
- https://github.com/adoxa/ansicon

In the [`SETUP`][SETUP] file we read:

> AnsiCon: I installed AnsiCon 1.24 which is a consol add on to make the XP and later console show ansi coloring (nice when running jregr), but I am unsure if it is required when using mintty.

Installing AnsiCon is no longer required, for Windows 10 has reintroduced native support for most escape sequences in the CMD. Besides, [Git for Windows] ships with a full fledged Bash terminal (mintty) which also supports Ansi colors, and most Windows users will probably have already installed Git to clone the Alan repository anyhow.

## CVS

- http://cvs.nongnu.org/

I'm not quite sure why the [`SETUP`][SETUP] file mentions installing CVS, since Alan is hosted via Git. Either these instructions refer to older versions of Alan (stored elsewhere) or Cygwin might require CVS to setup some dependencies.


-------------------------------------------------------------------------------

# MSYS2

Currently the Alan project doesn't provide makefiles for MSYS2 (Mingw). See my issue on this:

- https://bitbucket.org/alanif/alan/issues/2/add-msys2-support

Using MSYS2 instead of Cygwin has various benefits — indeed, MSYS2 was conceived as an improvement of Cygwin, and its based on Cygwin. Besides, it would be good if the Alan project natively supported building with MSYS2. 

MSYS2 already ships with many of the tools mentioned in the Cygwin [`SETUP`][SETUP] instructions: GCC, mingw-runtime, GDB, make, mintty. So there is no need to install them separately.

## Using MinGW 32 Under MSYS2 x64

Alan needs to be compiled for 32 bits.

One of the things I've found most confusing when I first installed MSYS2 had to do the 32/64 bit architecture issue. Unfortunately, the MSYS2 Wiki is not very clear on this point.

Basically, if you have a x64 machine you _should_ install MSYS2 for 64 bits (no need to install both MSYS2 x32 and x64, although you could do so), and then you'll need to manually install the MinGW 32 bit toolchain by yourself. MSYS2 x64 only provides the MinGW 64 bit toolchain, which _doesn't_ support cross-compiling to 32 bit (via `-m32`) — in theory, there is the `mingw-w64-cross-toolchain`, but in practice it's of limited use because there are no library packages for it.

So, to install MinGW 32 bit, open the __msys2__ shell and type:

    pacman -S mingw-w64-i686-toolchain

After installation, you'll be able to open the __mingw32__ shell (of MSYS2) and use GCC to compile to 32 bits.

> **NOTE** — For more info on the different shells/subsystems of MSYS2 (i.e. __msys2__, __mingw64__ and __mingw32__), see the [Subsystems] section in the [MSYS2 Introduction] at MSYS2 Wiki.


## Adapting Cygwin Makefiles

To enable MSYS2 support, just copy every `Makefile.cygwin` in the repository and rename it to `Makefile.Mingw`. This will allow make to detect MSYS2's MinGW shell and load the correct make files accordingly. The Cygwin make files should work out of the box under MSYS2.

For more information on how to port Cygwin scripts and packages to MSYS2, and regarding the differences between the two systems, refer to the MSYS2 Wiki:

- [How does MSYS2 differ from Cygwin]
- [Porting]
- [Creating Packages]


## CGreen

Currently, there is no CGreen package for MSYS2, so installing it will require some manual efforts.

See the following issues for some guidelines on how to set it up under Windows:

- https://github.com/cgreen-devs/cgreen/issues/188
- https://github.com/cgreen-devs/cgreen/issues/131

Otherwise, failing to install it, you can always build Alan without using CGreen tests, by excluding it from the make process via:

```
make CGREEN=no
```


-------------------------------------------------------------------------------

# WSL

Windows 10 introduces [WSL]  (Windows Subsystem for Linux), a compatibility layer for running Linux binary executables (in ELF format) natively.

Since Windows and WSL can interact with each other via Virtual File System (VFS) bridging, allowing to mix in the same toolchain usage of native Windows tools and tools from a Linux distro running under WSL, the WSL subsystem could be helpful in setting up the Alan work environment under Windows, especially for those third party tools which might prove hard to setup under Cygwin or MSYS2.

It's definitely a path worth exploring.

## WSL References

- [WSL Documentation] — at MS Docs.
    + [WSL interoperability with Windows]
- [Wikipedia » WSL]
- [Fun with the Windows Subsystem for Linux] — Windows Blogs article, 2016.
- [WSL File System Support] —  MSDN Developer Blog, 2016.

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

<!-- MSYS2 Wiki -->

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

