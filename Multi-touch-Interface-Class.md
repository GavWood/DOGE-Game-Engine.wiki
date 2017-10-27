The game engine supports multi-touch interactions through an interface class called ShTouch. ShTouch enables the game designer to experiment with multi-touch across Windows PC and mobile devices.

Multi-touch interactions include gestures like pinch zoom or rotate, scale and transform or even scenarios where different users control a mouse.

The following is an example code snippet that calculates the average position of all touches.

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

The ShTouch class is designed to make programming touch on a mobile device use the same paradigm as detecting mouse presses on a desktop machine.

When run on a mobile device you cannot detect the position of a finger when its not pressed on the screen. However, detecting a the location of touch on a mobile device is the same as detecting the location of the mouse pointer when a mouse button is pressed.

To deal with multiple mouse buttons without introducing a separate mouse class, the first mouse button returns a touch at index zero, and the second mouse button returns a touch at index one.

------------
The game engine uses a library called Many Mouse to provide support for more multi-touch on a Windows PC. Many Mouse was written by Ryan C. Gordon and others, and you can read about it here https://icculus.org/manymouse


