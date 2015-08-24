# Introduction
This page is meant to provide a complete list of dependencies you will need in order to successfully build the source code. At the moment, the list is **not complete** and is only available for Linux machines.

# Dependencies
## Building Java Codes
If you are interested to build Java source codes, you can easily build the software by issuing ``make`` (or ``make code``) in the top-level directory. You need only to make sure you have the following package installed.

    sudo apt-get install openjdk-7-jdk

## Building Documents
As a developer, you can build all documents (as well as Java source codes) by issuing ``make docs`` in the top-level directory. This requires following packages to be installed.

    sudo apt-get install texlive-latex-base
    sudo apt-get install texlive-latex-extra
    sudo apt-get install texlive-xetex
    sudo apt-get install latex-beamer
    sudo apt-get install pgf
    sudo apt-get install python-pygments
    sudo apt-get install ghostscript

Please send [me](mailto:mail@ghorbanzade.com) a note in case you found a dependency not listed here.