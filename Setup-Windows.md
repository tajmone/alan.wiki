
Guidelines on how to setup MS Windows OS to build Alan.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Cygwin vs MSYS2 vs WSL](#cygwin-vs-msys2-vs-wsl)
- [A Word of Warning](#a-word-of-warning)
- [Project Dependencies](#project-dependencies)
    - [CGreen](#cgreen)
    - [CVS](#cvs)

<!-- /MarkdownTOC -->

-----

# Cygwin vs MSYS2 vs WSL

Currently the official way to build the Alan project on Windows is via [Cygwin] _only_, but Makefiles for [MSYS2] are now also available (although some dependencies are missing). I'm also looking into exploiting WSL (Windows Subsystem for Linux) for building Alan by bridging Windows and Linux tools.

You'll find a dedicated Wiki page for each setup method:

- [Setup Cygwin]
- [Setup MSYS2]
- [Setup Windows]

The rest of this page will be dedicated to reviewing the required dependencies, which are common to all systems.

# A Word of Warning

Overall, setting up Windows for the Alan project, with all the third party tools, requires some complicate steps, partly due to the requirements of some very old third party tools, and partly to the lack of clear setup guidelines in the project.

Although it might be reasonable to expect that contributors to Alan (which is a programming language) would have enough skills and experience to deal with such problems, on the other hand easier access to the project would incentivate active contributions in various areas of the project, or building third party tools which might require accessing part of its source code.

# Project Dependencies

## CGreen

To install CGreen under Cygwin, use the cgreen-cygport script:

- https://github.com/cgreen-devs/cgreen-cygport 

## CVS

- http://cvs.nongnu.org/

I'm not quite sure why the [`SETUP`][SETUP] file mentions installing CVS, since Alan is hosted via Git. Either these instructions refer to older versions of Alan (stored elsewhere) or Cygwin might require CVS to setup some dependencies.


<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

<!-- Wiki pages -->

[Setup Cygwin]: ./Setup-Cygwin "Go to Wiki page"
[Setup MSYS2]: ./Setup-MSYS2 "Go to Wiki page"
[Setup Windows]: ./Setup-Windows "Go to Wiki page"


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

