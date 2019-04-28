
Guidelines on how to build Alan under MS Windows OS via [Cygwin].

Cygwin is the official Windows build tool in the Alan project.

> **WIP NOTE** — This page is still pretty much a draft under construction.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
- [Cygwin](#cygwin)
    - [CGreen](#cgreen)
    - [AnsiCon](#ansicon)
    - [CVS](#cvs)

<!-- /MarkdownTOC -->

-----

# Introduction

The Alan project is currently designed to support only [Cygwin] as the official way building to build under Windows (although MSYS2 Makefiles are now available, and mostly work).

Overall, setting up Windows for the Alan project, with all the third party tools, requires some complicate steps, partly due to the requirements of some very old third party tools, and partly to the lack of clear setup guidelines in the project.

Although it might be reasonable to expect that contributors to Alan (which is a programming language) would have enough skills and experience to deal with such problems, on the other hand easier access to the project would incentivate active contributions in various areas of the project, or building third party tools which might require accessing part of its source code.


-------------------------------------------------------------------------------

# Cygwin

In the [`SETUP`][SETUP] file we read:

> install cygwin, ensure you have selected xemacs/emacs, cvs, gcc, mingw-runtime, gdb, make. I also use [mintty] as a replacement for the Windows Command window.

I'm not sure if the above note was a recomandation to install mintty separately, but today Cygwin definitely ships with [Mintty].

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

