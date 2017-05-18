# Goal and aims

Create a game framework that can be used for learning, game jams and academic research.
In order to make the project more accessible the following aims are important.

**Thin Client**
Create a game framework that has the minimum of functionality and can be used in 
i.e. out of the box, it should have basic functionality e.g.

create the window or instance of the program
render ad-hoc vertex
render textures and materials
render sprites
font rendering
render models (skinning, lit and animated)
ability to program shaders
play sound
repsond to different input devices e.g. keyboard, touch, mouse and joystick

**Cross-platform**
The game framework should be built with cross-platform abstraction i.e. the top level 

**Minimal build times**
e.g. a clean build of the basic 3D scene test and the entire game framework code can be built in around 14s on a mid-2014 Mac Book Pro running Windows 10.

**Minimal reliance on STL**
Underlying game framework structures avoid use of STL. This reduces compile times, makes debugging easier, and importantly removes dynamic memory. STL can pre-allocate memory e.g. through reserve. However, these are not always used by programmers. Instead, the bespoke underlying structures e.g. BtQueue ensure that the amount of memory taken at runtime, once a program is running, stays the same.

**Reliance on third-party libraries**
The use of third party software is necessary and convenient. I have opted for smaller libraries, and those that have permissable licenses.

![Game engine architecture](https://www.baawolf.com/img/gameenginearchitecture.png)