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

Files are prefixed with a double letter - uppercase and then lower. e.g. Bt is used for BtQueue, where Bt are the abstracted data types.