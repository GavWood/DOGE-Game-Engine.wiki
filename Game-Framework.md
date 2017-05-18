## Aim

This project presents a game framework intended for:

* learning and experimenting with code;
* use in game jams;
* academic research.

## Goals and some of the "best practices" employed

**Thin Client**

Creating a game framework with minimum of functionality that can run "as is". This currently includes the ability to:

1. Create the window or instance of the program;
1. Render ad-hoc vertex;
1. Render textures and materials;
1. Render sprites;
1. Render fonts;
1. Render models (skinning, lit and animated);
1. Ability to program shaders;
1. Play sound;
1. Respond to different input devices e.g. keyboard, touch, mouse and joystick.

**Cross-platform**

The game framework is cross-platform i.e. the game logic does not need to worry about a particular platform or OS, although apps and games, can respond to the platform they are running upon.

**Minimal build times**

To speed up development it has been desirable to have fast build times. Currently a clean build of the entire game framework and the basic 3D scene unit test can be built in around 14s on a mid-2014 Mac Book Pro running Windows 10.

**Minimal reliance on STL**

Underlying game framework structures nearly entirely avoid STL. This reduces compile times, makes debugging easier, and importantly removes dynamic memory. STL can pre-allocate memory e.g. by using "reserve". However, these are not always used by programmers. Instead, the bespoke underlying structures e.g. BtQueue ensure that the amount of memory used at runtime stays constant. Note, there's no problem with apps using STL in the game logic implementation.

**Reliance on third-party libraries**

The use of third party software is necessary and convenient. I have opted for smaller libraries, and those that have permissable licenses.

## Game engine architecture

![Game engine architecture](https://www.baawolf.com/img/gameenginearchitecture.png)