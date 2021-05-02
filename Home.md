Welcome to the Pixel Editor wiki! :)

Pixel Editor is a 2D cross-platform engine that allows for the rapid development of games and visualizations. Its main purpose is to provide tools and libraries essential for any 2D game development.

# Editor Features:
### Already in:
* **Pixel Window UI (GUI)** - This allows the user to quickly construct debug tools and options used within the editor.
* **Pixel Editor** - The editor layer allows the user to quickly edit the current game world. It also contains various debug tools, camera controls, and game object manipulation tools.
* **Game Object**
* **Collision System**
* **Camera**
* **Grid** - a 2D grid that stores information about occupied areas by game objects with collision enabled (A*).
* **Basic AI object with steering behaviours**
* **Editable Object** - A special object that's geometry can be freely edited.
* **Pixel Math** - A custom math library.
* **Function Helpers**  - Performance timers and delays that can be used within the editor and game layer.
* **Projectile Manager** - Allows on fast projectile creation with various customization options. (Ability for projectiles to bounce off surfaces will be added soon)
* **Animation** - This system lives within the game object structure and allows the user to enable sprite-sheet animation. 
* **Physics** (external library)  - Integrated box2D library into the engine. More about box2d library can be found here - https://box2d.org/about/. A video showcasing this in action can be found here:  https://youtu.be/c9gVkmenb9k
* **Delay function** - Delay system that executes given function on a separate thread after a given delay. The function contains an overload that accepts a lambda expression or a function pointer with a parameter pack. It also supports custom return types. A video showcasing this in action can be found here:  https://youtu.be/mlAyoYsXXu8
* **Finite State Machine** - Allows game objects to enter various states and change between them.
* **Path Finding (A*)** - video showing the progress can be found here: https://youtu.be/f439jUq-peU
* **Tile Map**

### Currently working on:
* **Flow Fields** - To allow navigation for an extremely large number of agents.
* **Path Manager** - Manager for path requests
* **Refactoring** - Moving away from simple task mechanics (enum based) to Finite State Machine and custom states.

### To be added:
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