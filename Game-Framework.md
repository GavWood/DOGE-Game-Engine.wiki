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

**Loading times**

It is disappointing to wait for games to load and it is mostly avoidable. Keeping the code small will reduce loading times a little, but the biggest saving is organising assets efficiently and storing these in a compressed file. These archives can be loaded in a single read into memory.

Good organisation will ensure that the "mark up" stage is mimimal. Once loaded, all the assets need to be "marked up". This involves setting pointers to resource data, so the OpenGL and OpenAL libraries can be given that data.

Most of the games created with this game framework load in a couple of seconds.


**Playing is making**

Game frameworks can be created with the idea that the ability to "play" with ideas should be maximised. These include:

* Minimal build times
* Fast loading times
* Support for ad-hoc vertex rendering enabling experimentation with algorithms like impostering, voxel landscapes, particle systems etc.
* Support for open source model format that can be used in free modelling programs e.g. Collada. May expand to 3ds.
* Good debug primitives which enable scenes to be easily debugging
* Good asset management means that the programmer does not have to worry about loading assets
* Simple font rendering for debugging

## Game engine architecture

![Game engine architecture](https://www.baawolf.com/img/gameenginearchitecture.png)

