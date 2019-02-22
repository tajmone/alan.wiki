Guidelines on setting up the ALAN working environment.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
- [Required Tools](#required-tools)
    - [CGreen](#cgreen)
    - [Emacs](#emacs)
    - [Xrefactory](#xrefactory)
- [References to Repository Files](#references-to-repository-files)

<!-- /MarkdownTOC -->

-----

# Introduction

I'm trying to provide some helpful instructions on how to setup the working enviroment to build Alan under different OSs, in particular under Windows.

I'll cover detailed setup instructions for Windows in separate pages of the Wiki, this page provides an OS-agnostic overview of the required tools.

This page provides an OS-agnostic overview of the required tools, I'll cover detailed setup instructions for Windows in a separate Wiki page:

- [Setup Windows]

# Required Tools

These are the required tools and dependencies for all OSs:

## CGreen

- https://github.com/cgreen-devs/cgreen

CGreen is a cross-language unit testing and mocking framework for C and C++. The Alan project requires it for testing, although it can be disabled in the build process by using `make CGREEN=no`.

## Emacs

- https://www.gnu.org/software/emacs/

The Emacs editor is required in order to interact with Xrefactory, which is only available as an Emacs tool. If you're not going to use Xrefactory than you can just use any editor of your choice.

## Xrefactory

- http://www.xrefactory.com

Xrefactory (aka Xref, X-ref and Xref-Speller) is a very old tool. For details on its history, see Thomas explanation on his personal fork of Xref:

- https://github.com/thoni56/c-xrefactory#the-story

Thomas fork of Xrefactory contains an updated version of the tool, so probably you should install his copy instead of the original.

# References to Repository Files

The following files in the Alan repository provide guidelines on the requirements for building Alan under different OSs:

- [`SETUP`][SETUP]
- [`alan.readme`][alan.readme]
- [`alan.readme.linux`][alan.readme.linux]
- [`alan.readme.macosx`][alan.readme.macosx]
- [`alan.readme.windows`][alan.readme.windows]



<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

<!-- Wiki pages -->

[Setup Windows]: ./Setup-Windows "View Wiki page"

<!-- repo files -->

[SETUP]: ../blob/master/SETUP "View file"
[alan.readme]: ../blob/master/alan.readme "View file"
[alan.readme.linux]: ../blob/master/alan.readme.linux "View file"
[alan.readme.macosx]: ../blob/master/alan.readme.macosx "View file"
[alan.readme.windows]: ../blob/master/alan.readme.windows "View file"


<!-- EOF -->