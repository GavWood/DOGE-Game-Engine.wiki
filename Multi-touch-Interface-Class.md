The game engine supports multi-touch interactions through an interface class called ShTouch. ShTouch enables the game designer to experiment with multi-touch across Windows PC and mobile devices.

Multi-touch interactions include gestures like pinch zoom or rotate, scale and transform or even scenarios where different users use a mouse each.

The following is an example code snippet that calculates the average position of all touches on a scree or the position of all the mouse pointers whose mouse is being pressed when run on a Windows PC.

```
#include "BtBase.h"
#include "BtTypes.h"
#include "MtVector2.h"
#include "ShTouch.h"

MtVector2 v2SummedPositions( 0, 0 );
BtU32 count = 0;

for( BtU32 i=0; i<MaxTouches; i++ )
{
   if( ShTouch::IsHeld( i ) == BtTrue )
   {
      count++;
      v2SummedPositions += ShTouch::GetPosition(i);
   }
}
MtVector2 v2AveragePosition = v2SummedPositions / count;

```

The ShTouch class is designed to make responding to touch on a mobile device similar to responding to mouse presses on a desktop machine. This isn't completely possible as touches on mobiles cannot be currently hovered. However, touching the screen and pressing a mouse button can be detected using IsPressed or IsHeld event and you can get the position of the touch.

To deal with multiple mouse buttons without introducing a full mouse paradigm, the first mouse button returns a touch at index zero, and the second mouse button returns a touch at index one.

------------
The game engine uses a library called Many Mouse to provide support for more multi-touch on a Windows PC. Many Mouse was written by Ryan C. Gordon and others, and you can read about it here https://icculus.org/manymouse


