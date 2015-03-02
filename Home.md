Welcome to the q-gears wiki!

This is very much WIP with much information missing, please update if you have anything to add.

**Supported platforms:**

* Ubuntu 12.04/12.04 32/64bit.
* Windows Vista/7/8 32/64bit+.
* Windows XP (Note: This requires changing the platform tools set from "Visual Studio 2013 (v120)" to "Visual Studio 2013 - Windows XP (v120_xp) for all dependencies and building them with this tool set. Additionally Visual Studio 2013/Express itself can't be installed on Windows XP, even though the compiled binaries will run on XP.

Note that it is probably possible to use MingGW to build for Windows too - this isn't officially supported yet as we don't have full build instructions for this. 

**How to run QGears**
* Ensure you have the "QGearsmain" binary in the "output" directory you may need to copy this here.
* Ensure you have the orge render system dlls/so files here too. I had to copy them from  /usr/lib/x86_64-linux-gnu/OGRE-1.9.0/
* Run the QGearsmain binary, the first time it will ask for full screen, resolution and so on. To change this in the future simply delete or edit the q-gears.cfg file.
* Use F8 to access the main menu
* Use Alt+F4 to quit, or click the X if in windowed mode

If you encounter any problems running then check the q-gears.log file.

**Current work/TODO's**

**World map**
* World map animated textures need to be reversed.
* World map scripts need to be fully reversed, see: http://wiki.qhimm.com/view/FF7/WorldMap_Module/Script
* FF7 WM script to QGears LUA decompiler (Paul)
* Load world map file via OGRE resources rather than hard coded paths
* Support loading the snow field and underwater world maps, also requires the texture tables for these
* Change field walk mesh code so it can be reused for the world map

**Field**
* FF7 field script to QGears LUA decompiler (Paul/Tom)
* Manual conversion of FF7 bombing mission scripts to QGears LUA (Tom)
* Text boxes for dialog (Akari) - actually part of menu (??)
* Update QGears format to use "full" images for fields rather than tiles, we dont have a reason to use tiles and this can cause rendering artifacts due to floating point drift
* Write a QGears field editor

**Battle**
* TODO

**Menu**
* TODO

**Coding standard/style**
* Use spaces as tabs (4 spaces per "tab")
* Use override when overriding a virtual method
* Do not mark methods virtual unless it is intended that the derived type will override
* If you have virtual methods ensure the destructor is virtual too
* When defining "empty" constructors/dtors/etc use the C++11 = default syntax
* Fix any warnings you introduce, try to fix any warnings in the area you are working in
* To prevent assignment or copy construction use the C++11 = deleted syntax
* Do not use goto
* Do not use placement new
* Do not use multiple inheritance (exception: implementing multiple interfaces)
* Do not use malloc and free (see below for new/delete info)
* Do not use raw new/delete unless necessary (some ORGE API's enforce this) Instead use std::unique_ptr or std::shared_ptr, shared_ptr should be a last resort, always prefer unique_ptr. This also means do not use malloc or free unless there is an exceptional case for this
* Never add using namespace to any .h/header file
* Add unit tests where it makes sense, prefer tests that do not require loading external files etc
* Do not use C-style casts, use C++ reinterpret_cast, static_cast, const_cast, dynamic_casts's instead, ideally you should only be using static_cast.
* Do not use #define's for constants, use const typename varname = constant; instead
* Keep an eye on the travis status on your pull request, just because it builds on your machine doesn't automatically mean it works on all OS'es and compilers.
