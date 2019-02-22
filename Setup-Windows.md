
Guidelines on how to setup MS Windows OS to build Alan.

> **WIP NOTE** — This page is still pretty much a draft under construction.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
- [Cygwin](#cygwin)
    - [CGreen](#cgreen)
- [MSYS2](#msys2)
    - [CGreen](#cgreen-1)

<!-- /MarkdownTOC -->

-----

# Introduction

The Alan project currently supports building with [Cygwin] only, but I'm trying to make it work also with [MSYS2].


# Cygwin

## CGreen

To install CGreen under Cygwin, use the cgreen-cygport script:

- https://github.com/cgreen-devs/cgreen-cygport 


# MSYS2

Currently the Alan project doesn't provide makefiles for MSYS2 (Mingw). See my issue on this:

- https://bitbucket.org/alanif/alan/issues/2/add-msys2-support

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

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

[WSL]: https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux

[MSYS2]: https://www.msys2.org/ "Visit MSYS2 website"

[Cygwin]: https://www.cygwin.com/ "Visit Cygwin website"

<!-- Issues -->

[Issue #188]: https://github.com/cgreen-devs/cgreen/issues/188

<!-- MSYS2 Wiki -->

[How does MSYS2 differ from Cygwin]: https://github.com/msys2/msys2/wiki/How-does-MSYS2-differ-from-Cygwin "Visit MSYS Wiki page"
[Porting]: https://github.com/msys2/msys2/wiki/Porting "Visit MSYS Wiki page"
[Creating Packages]: https://github.com/msys2/msys2/wiki/Creating-packages "Visit MSYS Wiki page"

<!-- EOF -->

