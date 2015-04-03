This page provides a description of the camera's functionality and implementation.

#### Overview
Our game uses an upwards scrolling camera that moves in relation to the position of both characters. When either character leaves the view of the camera, it begins to shake. When both characters reach the victory point it moves upwards before loading the next level.

#### Game objects/prefabs
We currently have two camera prefabs:
- The Game Camera (Assets/Objects_Characters/GameCam_WithAudio/MainCamera)
- The Menu Camera (Assets/Objects_Characters/MainCam_WithAudio/MainCamera)

Both cameras have three objects attached to them:
- Narration Manager (responsible for triggering and playing bits of narration)
- Sound Manager (plays sound effects)
- Music Manager (plays BGM)

#### The Game Camera
The movement of the level camera is controlled by two scripts:
- CameraMove.cs (main movement controller)
- CameraPanUp.cs (pans the camera up on reaching the Victory point)

**CameraMove.cs** has five different methods, which are toggled between using the Camera Mode public variable (accepts an int between 1 and 5).

**1:** 
Moves up and down depending on whether the characters are outside of a central tolerance area

**2:**
Moves in time with the middle point between both characters

**3:**
Moves in time with BBW

**4:**
Readjusts to the centre of the screen when the characters are in the top quarter of the screen

**5 (currently preferred camera):**
Readjusts so that both characters are in the bottom quarter of the screen when they reach the top quarter

 