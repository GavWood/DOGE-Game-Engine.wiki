## Game framework folder structure for code

The top folder structure of the game framework is currently organised into folders:

### GameFramework

Game framework thin client itself. Contains abstracted engine and platform specific implementations

### GameFramework_Documents

Currently used for software license and link to third party libraries


### GameFramework_Packer

Software to pack assets into archives. This reduces the build time of the main source code, because the same person rarely needs to build the source code and assets at the same time.


### GameFramework_ThirdParty

Third party software libraries needed by the engine


### GameFramework_Tutorials               

A set of tutorials which also function as unit tests for the game framework

## File naming conventions for code

Class names and their filenames are prefixed with a double letter - uppercase and then lower.

This has been chosen in preference to namespaces, which are likely a better approach. Personally, I don't like the std:: etc. prefix, and as an example, having maths abstracted data types beginning with the prefix Mt has let me pull in other programmers graphics code which invariably include a vec3 type - and the use of Mt has meant that this has been error free, without needing to change namespace.

e.g.

* Bt - Base types
* Ba - Binary archive
* Dy - Dynamics - for physics bodies
* Er - Error logging
* Fs - File system


