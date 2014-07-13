Welcome to the q-gears wiki!

This is very much WIP with much information missing, please update if you have anything to add.

**Supported platforms:**

* Ubuntu 32/64bit.
* Windows Vista/7/8 32/64bit.

**Requirements:**

* Ogre 1.8.1
* cmake

**Supported compilers/tool chains**
* Tested with g++ 4.8.2 on Debian

Note: CMake build errors should yield enough information about missing requirements.


**What to do once built:**
* Ensure you have the "QGearsmain" binary in the output "directory" you may need to copy this here.
* Ensure you have the orge render system dlls/so files here too. I had to copy them from  /usr/lib/x86_64-linux-gnu/OGRE-1.8.0/
* Run the QGearsmain binary, the first time it will ask for full screen, resolution and so on. To change this in the future simply delete or edit the q-gears.cfg file.
* Use F8 to access the main menu
* Use Alt+F4 to quit, or click the X if in windowed mode

If you encounter any problems running then check the q-gears.log file.

# **Engine feature state/todo list/hacking**:

## Kernel
 * ?

## Field
### Scripting system
 * Partly implemented (?)

### Walkmesh loading/collision
 * Done

### Field background image loading/animations
 * Done

## Menu
 * ?

## World map
 * Not yet implemented (?)

## Battle 
 * ?

## mini game
 * Not yet implemented (?)