Welcome to the q-gears wiki!

This is very much WIP with much information missing, please update if you have anything to add.

**Supported platforms:**

* Ubuntu 32/64bit.
* Windows Vista/7/8 32/64bit.
* Windows XP (Note: This requires changing the platform tools set from "Visual Studio 2013 (v120)" to "Visual Studio 2013 - Windows XP (v120_xp) for all dependencies and building them with this tool set. Additionally Visual Studio 2013/Express itself can't be installed on Windows XP, even though the build binaries will run on XP.

**Requirements:**

* Ogre 1.9.0
* cmake

**Supported compilers/tool chains**
* Tested with g++ 4.8.2 on Debian

Note: CMake build errors should yield enough information about missing requirements.


**What to do once built:**
* Ensure you have the "QGearsmain" binary in the output "directory" you may need to copy this here.
* Ensure you have the orge render system dlls/so files here too. I had to copy them from  /usr/lib/x86_64-linux-gnu/OGRE-1.9.0/
* Run the QGearsmain binary, the first time it will ask for full screen, resolution and so on. To change this in the future simply delete or edit the q-gears.cfg file.
* Use F8 to access the main menu
* Use Alt+F4 to quit, or click the X if in windowed mode

If you encounter any problems running then check the q-gears.log file.

# **Engine feature state/todo list/hacking**:

## Kernel
 * ?

## Field
### Scripting system
 * Almost able to read game native formats, script converting needs some work and all functions implementing

### Walkmesh loading/collision
 * Done

### Field background image loading/animations
 * Done

## Menu
 * ?

## World map
 * PC and PSX mesh can be loaded
 * Texture loading currently being implemented
 * Field models are TODO - might be the same as field model parser (?)
 * Encounter info is TODO and not reversed (?)
 * Skybox textures are unknown/not reversed?
 * Scripts are also unknow/TODO

## Battle 
 * ?

## mini game
 * Not yet implemented (?)