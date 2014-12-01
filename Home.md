Welcome to the q-gears wiki!

This is very much WIP with much information missing, please update if you have anything to add.

**Supported platforms:**

* Ubuntu 12.04/12.04 32/64bit.
* Windows Vista/7/8 32/64bit+.
* Windows XP (Note: This requires changing the platform tools set from "Visual Studio 2013 (v120)" to "Visual Studio 2013 - Windows XP (v120_xp) for all dependencies and building them with this tool set. Additionally Visual Studio 2013/Express itself can't be installed on Windows XP, even though the build binaries will run on XP.

Note that it is probably possible to use MingGW to build for Windows too - this isn't officially supported yet as we don't have full build instructions for this.

**How to run QGears**
* Ensure you have the "QGearsmain" binary in the "output" directory you may need to copy this here.
* Ensure you have the orge render system dlls/so files here too. I had to copy them from  /usr/lib/x86_64-linux-gnu/OGRE-1.9.0/
* Run the QGearsmain binary, the first time it will ask for full screen, resolution and so on. To change this in the future simply delete or edit the q-gears.cfg file.
* Use F8 to access the main menu
* Use Alt+F4 to quit, or click the X if in windowed mode

If you encounter any problems running then check the q-gears.log file.
