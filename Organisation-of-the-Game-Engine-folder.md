Once the game engine has been downloaded from source control you can see its complete structure in the file system, whether this is the Windows' filing system, or the filing system of a Mac.

### \GameFramework

The game framework thin client. Contains abstracted engine and platform specific implementations to build across iOS, Mac OS X and Windows.

### \Documentation

This contains readme(s) for the game engine. This includes: description of third party libraries.

### \GameFramework_Packer

The packer places packed assets into archives. This reduces the build time of the main source code, if you are just working on programming code.

### \GameFramework_ThirdParty

Third party software libraries needed by the engine


### \CardBasedGames               

A set of tutorials which also function as unit tests for the game engine that use a paradigm of cards.

### \3D-Demos

These tutorials demonstrate 3D rendering.

## File naming conventions for code

Class names and their filenames are prefixed with a double letter - uppercase and then lower.

This has been chosen in preference to namespaces, which are likely a better approach. Personally, I don't like the std:: etc. prefix, and as an example, having maths abstracted data types beginning with the prefix Mt has let me pull in other programmers graphics code which invariably include a vec3 type - and the use of Mt has meant that this has been error free, without needing to change namespace.

e.g.

* Bt - Base types
* Ba - Binary archive
* Dy - Dynamics - for physics bodies
* Er - Error logging
* Fs - File system


