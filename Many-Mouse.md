The game engine uses a library called Many Mouse to provide support for more than one mouse.

Many Mouse was written by Ryan C. Gordon and others, and you can read about it here https://icculus.org/manymouse/

The library is useful for a game engine because it lets the game designer experiment with multi-touch interactions. Multi-touch interactions include gestures like pinch zoom or rotate, scale and transform.

The game engine uses an abstraction for Many Mouse that means multi-touch interactions can be tested without deploying to a mobile phone, or use a touch screen display. The interface class ShTouch works in the same manner on mobile platforms.

The following is an example code snippet that can calculate the average position of all the connected mice that are being held.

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


