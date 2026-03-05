# About

Welcome to the Goo-Engine developer Wiki

This guide is for compiling your own builds of goo-engine

As of now, there are only guides for Windows and Linux

This wiki works for the original goo-engine repo

access it [Here](https://github.com/dillongoostudios/goo-engine)


# Building on Windows

To build on Windows, you must have cmake and Visual Studio Build tools installed

Install Visual Studio 22 or 26, You wont need the IDE, only the Build Tools

- [Get Visual Studio](https://visualstudio.microsoft.com/)
- [Get CMAKE](https://cmake.org/download/)

Create a fresh directory, like ```Goo-Build```

Open the Developer Command Prompt/Powershell and run

```set GIT_LFS_SKIP_SMUDGE=1```

Then clone and select right branch.

```git clone https://github.com/GradientGamer-XD/goo-engine/ -b goo-engine-v<blender version>-release```

or

```git clone https://github.com/dillongoostudios/goo-engine/ -b goo-engine-v<blender version>-release```

replace `<blender version>` with one of the availabe release
- 3.6
- 4.0
- 4.0
- 4.1
- 4.2
- 4.3
- 4.4

## IMPORTANT
After cloning, do ```cd goo-engine``` and run ```git config lfs.url "https://projects.blender.org/blender/blender.git/info/lfs"```
This forces git to use Blender's LFS host, not the GitHub one

## Compile
run ```make update``` and then ```make```

Installed binaries will be found in a folder similar to ```build_windows_x64_vc17_Release``` in the ```Goo-Build``` folder


# Linux (Debian)

Building on Linux is a bit different.

Its best to have the shell enviornment elevated ```sudo su``` This however will lock any directories created, to modify them, your file manager must elevated or use commands in the shell

First, create a fresh directory ```mkdir Goo-Build``` and then ```cd Goo-Build```

Then run ```export GIT_LFS_SKIP_SMUDGE=1```

Then clone and select right branch.

```git clone https://github.com/GradientGamer-XD/goo-engine/ -b goo-engine-v<blender version>-release```

or

```git clone https://github.com/dillongoostudios/goo-engine/ -b goo-engine-v<blender version>-release```

replace `<blender version>` with one of the availabe release
- 3.6
- 4.0
- 4.0
- 4.1
- 4.2
- 4.3
- 4.4

Next, Clone blender and match the blender version to the Goo engine version

```GIT_LFS_SKIP_SMUDGE=0 git clone https://projects.blender.org/blender/blender -b blender-v<blender version>-release```

cd into the **Blender** repo

run ```py ./build_files/build_enviornment/install_linux_packages.py```

run ```make update```

after so

go into ```./lib```

remove ```linux_x64```

set directory to the ```./lib``` folder

run ```GIT_LFS_SKIP_SMUDGE=0 git clone https://projects.blender.org/blender/lib-linux_x64 -b blender-v<blender version>-release```
rename ```lib-linux_x64``` to ```linux_x64```

Cd into the ```goo-engine``` repo

copy the ```linux_x64``` folder from your blender ```lib``` folder into the goo-engine ```lib``` folder



## Compile
delete ```release/datafiles``` folder and replace it with the blender one.

*KEEP THE SPLASH IMAGE FILE BEFORE DELETING*

finally, run ```make```







