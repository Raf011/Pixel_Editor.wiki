
https://youtu.be/BrWLUuTe3Bo

Welcome to the Pixel Editor wiki! :)


Pixel Editor is a 2D cross-platform engine that allows a rapid development of games and visualizations. Its main purpose is to provide tools and libraries essential for any 2D game development.


# Editor Features:
### Already in:
* **Pixel Window UI** - Allows the user to quickly construct debug tools and options used within the editor.
* **Pixel Editor** - Editor layer allows the user to quickly edit the current game world. It also contains various debug tools, camera controls, and game object manipulation tools.
* **Game Object**
* **Collision System**
* **Camera**
* **Grid** - a 2D grid that stores information about occupied areas by game objects with collision enabled (A*).
* **AI**
* **Editable Object** - A special object that's geometry can be freely edited.
* **Pixel Math** - A custom math library.
* **Function Helpers**  - Performance timers and delays that can be used within the editor and game layer.
* **Projectile Manager** - Allows on fast projectile creation with various customization options.
* **Animation** - This system lives within the game object structure and it allows the user to enable sprite-sheet animation. 

### To be added:
* **Finite State Machine** - Allows game objects to enter various states and change between them. (this is 95% ready)
* **Path Finding (A*)**
* **Physiscs** 
* **Ability to change textures from the editor level** 
* **Saving and loading system**
* **Visual Scripting system**
* **Audio System**
* **Triggers**
* **Inventory system**
* **LUA/C# support**
* **Memory Visualiser**
* **Plugin Support**

### Reference: 
Pixel Editor is built upon the olcPixelEngine, which is a single file, cross-platform graphics, and user input framework developed by David Barr. This file provides the core utility set of the olc::PixelGameEngine, including window creation, keyboard/mouse input, main game thread, timing, pixel drawing routines, image/sprite loading and drawing routines, and a bunch of utility types to make rapid development of games/visualizations possible.