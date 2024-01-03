## **Entity:gebLib_ChatAddText( varargs ) [SHARED]**
Sends a chat message to a player. Uses [chat.AddText](https://wiki.facepunch.com/gmod/chat.AddText) internally. 
### Arguments
> table Color - Will set the color for all following strings until the next Color argument.

> string - Text to be added to the chat box.

> Player - Adds the name of the player in the player's team color to the chat box.

> any - Any other type, such as Entity will be converted to string and added as text.

## **Entity:gebLib_PlaySequence( slot, sequence, cycle, autoKill ) [SHARED]**
Plays a sequence (animation) on a player. Doesn't support playback rate  
### Arguments
> number Slot - Gesture Slot of the sequence. Check [GESTURE_SLOT](https://wiki.facepunch.com/gmod/Enums/GESTURE_SLOT)

> any Sequence - Sequence. Can be a number or a string

> number Cycle - Cycle of the animation

> bool AutoKill - Stop the animation after it's ended. Set to false if you need the animation to be looped ( sequence needs to have "loop" enabled in qc )

## **Entity:gebLib_PlayAction( sequence, playback ) [SHARED]**
Plays an action (animation) on a player. Supports playback rate, but doesn't support cycles and loops.
### Arguments
> any Sequence - Sequence. Can be a number or a string

> number PlaybackRate - Playback rate of the animation

## **Entity:gebLib_StopAnim( slot ) [SHARED]**
Stops player's current animation in the chosen slot.
### Arguments
> number Slot - Gesture Slot of the sequence. Check [GESTURE_SLOT](https://wiki.facepunch.com/gmod/Enums/GESTURE_SLOT)

## **Entity:gebLib_StopAction() [SHARED]**
Stops player's current action.

## **Entity:gebLib_PauseAnim( slot ) [SHARED]**
Pauses player's current animation in the chosen slot.
### Arguments
> number Slot - Gesture Slot of the sequence. Check [GESTURE_SLOT](https://wiki.facepunch.com/gmod/Enums/GESTURE_SLOT)

## **Entity:gebLib_PauseAction() [SHARED]**
Pauses player's current action.

## **Entity:gebLib_ResumeAnim( slot, playback ) [SHARED]**
Resumes player's current animation in the chosen slot with a given playback rate.
### Arguments
> number Slot - Gesture Slot of the sequence. Check [GESTURE_SLOT](https://wiki.facepunch.com/gmod/Enums/GESTURE_SLOT)

> number PlaybackRate - Playback rate of the animation

## **Entity:gebLib_ResumeAction( playback ) [SHARED]**
Resumes player's current action with a given playback rate.
### Arguments
> number PlaybackRate - Playback rate of the animation


