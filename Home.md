**Description:** A small sandbox game written in Java. Disclaimer: this game was made purely as an exercise in learning and is not super entertaining.

## **Technologies Used**
* **Slick**, a 2D graphics library for Java ([Github Repo](https://github.com/ariejan/slick2d))
* **Gimp**, a free open source image editor. I used this to create all of the graphics for the game ([Gimp Homepage](https://www.gimp.org/))
* **Eclipse**, a free Java IDE ([Eclipse Homepage](https://eclipse.org/))
* **Java** (Of course!), [Java Home](https://java.com/en/)

## **Challenges**
* **Learning the basics of Git**: Having never used version control before, learning how to use git was difficult at 
                                  first.
* **Performance Optimizations**: This was definitely the biggest issue. Loading and rendering hundreds of images at a time bogged down performance very quickly. The solution was putting all block textures into a single image file (a sprite sheet) and not rendering much of what wasn't on the screen. Chunks of blocks were stored in an array and only the closest chunks to the player were drawn.
* **Creating UI Elements By Hand**: Slick surprisingly didn't provide a simple way to create UI elements such as buttons.
                                    So, buttons were textured squares or rectangles that checked if the mouse was inside
                                    of them when the left mouse button was pressed. In addition, inventory slots also had to be programmed to be responsive (change color on mouse hover for example) and functional.
* **Physics**: Ensuring physics calculations were fast yet also accurate was key. Because all entities were upright (no rotation) squares, no math intensive calculations had to be made. The only real issue was when frame rate was too low, physics calculations became more spaced out sometimes allowing the player to fall through blocks. The solution was to take into account the time elapsed since the last frame. 

## **Key Features**
* A basic **lighting system** custom written for this game
  - A basic rundown of how this works: Blocks with no foreground such as dirt or stone are lightsources and distribute 
    light to nearby blocks. The light provided decreases with distance from the source. To graphically draw light and dark
    a semi-transparent black box is drawn over all blocks, and transparency decreases with lack of light. 
    (No light = only a black box is visible)
* **Modifiable terrain**
* Dynamic **chunk system** that only draws parts of the map on the screen to **improve performance**
* An **inventory system** that allows players to access and use items they pick up
* New blocks and items can easily be added to the game
* Basic **procedural terrain generation** (Trees, hills, block types that appear change with depth)
* Player **collision detection** to prevent falling through the world and other basic physics things (Gravity!)

## **Screenshots**
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/menu.png" width="250"> 
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/inventory.png" width="250"> 
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/screenshot1.png" width="250">                             
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/screenshot2.png" width="250">


