# Welcome to the QuME wiki!
## What you need to start
QuME was written to exclusively use wxWidgets so it should be pretty much platform independent as long as you have wxWidgets installed on your system. It also requires OpenGL, but it really isn't used at this point, it's just a placeholder for future expansion. The render loop is in place and active, but I haven't written anything that uses it yet. It just shows a black square to the right for now. This is a Code::Blocks project, so you'll also need that to compile right now. The settings are for a Linux system, but aside from the library linkage, nothing else should need to be changed for, say, Windows. I'd like to get some sort of platform independent makefile system in place, someday...

I'd really like some help improving my code, contributions are welcome.

## What it does
QuME is simply a map geometry exporter for Quake 2. Old, I know. But the format is understandable, so I worked with what I know. It will open a standard Quake 2 .bsp file, and export to a WaveFront .obj/.mtl file set. It also lets you examine the properties of various map data, like textures and entities. It's not much to look at now, but it'll get better in the future.

I want to make improvements to QuME, perhaps more browsers and exporters. Along with an improved raw brush decompiler.

## What It Needs To Run
QuME needs to have the Quake 2 .pak files extracted to the baseq2 folder. It currently uses .bsp files and .wal files only. To open the .obj/.mtl files generated via export in your 3D modeling app, you will need the .wal files converted over to .jpg and in the same folder as the originals.

## The Code
QuME was written in C++. I tried to separate each bsp chunk handler into a separate source file, along with a central manager object, QuME_BSP_Data. The main application message handlers are in QuME_Main.cpp, which is responsible for creating and maintaining the UI. I tried experimenting with threading for the BSP load processing steps to speed up UI response times, and for a nifty progress bar.

Hopefully I haven't made too many mistakes along the way, but I'd really appreciate suggestions for improvements in my coding style.

-CrowbarBarian