**Description:** A small sandbox game written in Java.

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

## **Technologies Used**
* **Slick**, a 2D graphics library for Java ([Github Repo](https://github.com/ariejan/slick2d))
* **Gimp**, a free open source image editor. I used this to create all of the graphics for the game ([Gimp Homepage](https://www.gimp.org/))
* **Eclipse**, free Java IDE ([Eclipse Homepage](https://eclipse.org/))

## **Screenshots**
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/menu.png" width="250"> 
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/inventory.png" width="250"> 
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/screenshot1.png" width="250">                             
<img src= "https://github.com/NaphidMc/Sandbox/blob/master/screenshots/screenshot2.png" width="250">


