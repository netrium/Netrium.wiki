## Requirements

* [Haskell Platform](http://hackage.haskell.org/platform/) for your operating system
* [Graphviz](http://www.graphviz.org/)

## Building the source

This assumes that you have the Haskell Platform installed.

1. Get the latest release from GitHub (either download it, or use git to clone it)
2. Open the terminal window/command line in your operating system
3. Update Cabal, using the command ```cabal update```. If you see error messages here, ensure that the Haskell Platform succesfully installed.
4. Navigate to the folder you downloaded Netrium to, and issue the command ```cabal install```

## Note on OSX

In newer versions of XCode, the standard /Developer/ folder has been removed. The Haskell Platforms released in 2011 assume that gcc is housed in /Developer/, so this may cause build failure. Please see the Haskell site for more assistance.
