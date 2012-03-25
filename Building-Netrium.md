# Building Netrium from Source

## System Requirements

* A Unix based (Linux or OS X) operating system, or Microsoft Windows
* For very large contracts with a high number of conditional paths, you will need at least 512mb of memory.  
* Contract storage depends on a number of factors, and can easily be as large as 30mb per contract (when using the --fast compilation option. Without --fast, it can hit hundreds of mb).

## Dependencies

* [Haskell Platform](http://hackage.haskell.org/platform/) for your operating system
* [Graphviz](http://www.graphviz.org/)

## Building the source

This assumes that you have the Haskell Platform and GraphViz installed.

1. Get the latest release from GitHub (either download it, or use git to clone it)
2. Open the terminal window/command line in your operating system
3. Update Cabal, using the command ```cabal update```. If you see error messages here, ensure that the Haskell Platform succesfully installed.
4. Navigate to the folder you downloaded Netrium to, and issue the command ```cabal install```

## Note on OS X

In newer versions of Xcode (4.3 and newer), the standard /Developer/ folder has been removed. The Haskell Platforms released in 2011 assume that gcc is housed in /Developer/, so this may cause build failure. Please see the [Haskell site](http://haskell.1045720.n5.nabble.com/ghc-7-0-4-with-the-new-Xcode-4-3-td5493005.html) for more assistance.
