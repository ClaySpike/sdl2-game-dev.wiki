This is Part 1 in this SDL2 guide. This part will go over how to set up the project development environment. I will not go over how to install the SDL2 development libraries for that go to [the SDL2 Wiki](https://wiki.libsdl.org/Installation). This part will go over the project structure that I used as well as how the Makefile works.

# The Project Structure
There are 2 main folders in the project directory, "build" and "src". 

"build" is where the executable file will be made as well as any .o and .d files that are used to speed up compilation. The .o and .d files are inside "build/src" to keep it a little more tidy.

"src" is where all of the source code and assets will be. .c files will be directly inside "src", .h or header files will be in "src/include", and game assets will be in "src/assets". Game assets are defined as being things such as images, fonts, and sounds. These can be further catagorized within assets if it starts to get cluttered.

# The Makefile
This Makefile was adapted from [makefiletutorial.com](https://makefiletutorial.com/). They have a great write up there on the specifics of what it does, but I will give a brief description of its features.

This Makefile will automatically adapt to the Project as files are added to it. It will also automatically calculate what the C files are dependent on using the .d files in the build directory. This means that it will only recompile the C files that use that header file, decreasing compilation time.