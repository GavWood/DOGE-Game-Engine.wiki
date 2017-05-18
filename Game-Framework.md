# Goal and aims

The project intended to crate a game framework that can be used for learning and experimenting with code, can be used in game jams and academic research. In doing this, the following are important:

**Thin Client**

Creating a game framework with minimum of functionality that can run "as is" providing basic functionality including:

1. create the window or instance of the program
1. render ad-hoc vertex
1. render textures and materials
1. render sprites
1. font rendering
1. render models (skinning, lit and animated)
1. ability to program shaders
1. play sound
1. repsond to different input devices e.g. keyboard, touch, mouse and joystick

**Cross-platform**

The game framework should be built with cross-platform abstraction i.e. game logic level code does not need to address a particular platform or OS, although apps and games, should be aware of what platform they are running upon.

**Minimal build times**

To speed up development its desirable to have quick build times e.g. a clean build of the basic 3D scene test and the entire game framework code can be built in around 14s on a mid-2014 Mac Book Pro running Windows 10.

**Minimal reliance on STL**

Underlying game framework structures nearly completed avoid STL. This reduces compile times, makes debugging easier, and importantly removes dynamic memory. STL can pre-allocate memory e.g. by using "reserve". However, these are not always used by programmers. Instead, the bespoke underlying structures e.g. BtQueue ensure that the amount of memory used at runtime stays constant. Note, there's no problem with apps using STL in the game logic implementation.

**Reliance on third-party libraries**

The use of third party software is necessary and convenient. I have opted for smaller libraries, and those that have permissable licenses.

![Game engine architecture](https://www.baawolf.com/img/gameenginearchitecture.png)