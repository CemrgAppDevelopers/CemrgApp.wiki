
This guide assumes you're only building, so you'll be cloning from the 
main CemrgApp repository. 
If you are contributing something, please follow the instructions laid out 
in the [corresponging wiki](https://github.com/OpenHeartDevelopers/CemrgApp/wiki/Contribute-to-CemrgApp),
which teaches you to fork CemrgApp to your account and guide you to 
branch off from `development`.

##### Table of Contents  
+ [Preliminaries](#preliminaries) 
+ [Clone the sources for MTIK and CemrgApp](#cloning) 
+ [Configuration and Building](#configuration)

<a name="preliminaries"/>

## Preliminaries 

In all cases, Git, CMake, and Git are required. 
Installation changes depending on the operating system. 
Below brief instructions for ubuntu (and maybe other debian distros) 
and macOS. 

**CMake > 3.22:** Download an appropriate version from 
[this website](https://cmake.org/download/). 

**Qt:** You need [version](https://download.qt.io/archive/qt/5.12/5.12.10/) `5.12.10`.

For linux you can try 
```bash
wget https://download.qt.io/archive/qt/5.12/5.12.10/qt-opensource-linux-x64-5.12.10.run
```

#### Linux (Ubuntu 18.04 and greater)
Do a `sudo apt update` before starting. 

**Git:** `sudo apt install git-core` 

You also need other libraries: 

```bash
sudo apt install mesa-common-dev -y 
sudo apt install libglu1-mesa-dev -y 
sudo apt install libtbb  -y 

sudo apt install libfontconfig1 -y 
sudo apt install libxt-dev -y 
sudo apt install libtiff5-dev -y 
sudo apt install doxygen -y 

# install the following if you're building on Ubuntu 22.04 
# sudo apt install libtbb2 
# sudo apt install libqt5widgets5 
```

#### macOS (intel chips)
You need to install the command line tools `sudo xcode-select --install`. 
Use [homebrew](https://brew.sh) as your package manager. 

**Git:** `brew install git` 

You also need other libraries: 

```bash
brew install openlibm
brew install gmp
# brew link gmp # use this if it does not work
```

<a name="cloning"/>

## Clone the source code for MITK and CemrgApp 

[MITK](www.mitk.org) is a tool for image analysis and processing. 
We build CemrgApp as an _extension_ of MITK, keeping only the core 
modules and user interface bases, dispensing with everything else. 

Before starting, assume the following: 
```bash=
$QT=/path/to/Qt
$MITK_SOURCE = /path/to/source_folders/mitk
$CEMRG_SOURCE = /path/to/source_folders/cemrgapp
$CEMRG_BUILD = /path/to/cemrgapp/build/folder
```

Currently, CemrgApp is built on top of MITK v2018.04.2. 
Clone it with the following command: 

```bash
cd /path/to/source_folders
# the next command will download the file to the $MITK_SOURCE folder
git clone --branch v2018.04.2 https://phabricator.mitk.org/source/mitk.git mitk
```

> We are currently upgrading building CemrgApp on top of MITK v2021.10, the 
> instructions would not change, only the branch flag in the previous command.

Next, clone CemrgApp
```bash
cd /path/to/source_folders
https://github.com/OpenHeartDevelopers/CemrgApp.git
```

Create the build directory:
```bash
mkdir -p $CEMRG_BUILD
```

### Modifications to MITK source code

> Important! We made a repository to help with these small modifications. Check it out [here](https://github.com/OpenHeartDevelopers/code_patches/tree/main/v2018.04.2)

We need to deactivate the creation of MITK's own MitkWorkspace app. 
This is done in `$MITK_SOURCE/Applications/AppList.cmake`. Make sure 
both variables are set to `OFF`, as shown: 

```cmake
option(MITK_BUILD_APP_Workbench "Build the MITK Workbench executable" OFF)
option(MITK_BUILD_APP_FlowBench "Build the MITK FlowBench executable" OFF)
```

Next, turn testing `OFF` in the `$MITK_SOURCE/CMakeExternals/Eigen.cmake`, 
by setting the line: 

```cmake
-DBUILD_TESTING:BOOL=OFF
```

<a name="configuration"/>

## CMake configuration and build

Configuration of CMake is different between operating systems. 
In all cases, the CMake variable `CMAKE_PREFIX_PATH` to a specific path. 

Move into the build directory, `cd $CEMRG_BUILD`, then do one of the following:

> Configuration for **Windows** will be explained in the Appendix, 
> at the bottom of this page.

**Linux**
```bash
ccmake -DCMAKE_PREFIX_PATH=$QT/5.12.10/gcc_64 $MITK_SOURCE
```

**macOS**
```bash
ccmake -DCMAKE_PREFIX_PATH=$QT/5.12.10/clang_64 $MITK_SOURCE
```
### Setting CMake variables

Press <kbd>C</kbd> to configure, then <kbd>E</kbd> when indicated. 
Press <kbd>T</kbd> to toggle `ON` the advanced configuration variables.
Modify the following: 

| Variable | Value | Operating system |
| -------- | -------- | -------- |  
| `BUILD_TESTING` | `OFF` | all |
| `CMAKE_BUILD_TYPE` | `Release` | all |
| `MITK_EXTENSION_DIRS` | `/path/to/source_folders/cemrgapp` | all | 
| `MITK_BUILD_ALL_PLUGINS` | `ON` | all |
| `CMAKE_CXX_FLAGS` | `-isysroot /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk` | macOS |
| `CMAKE_C_FLAGS` | `-isysroot /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk` | macOS |


Press <kbd>C</kbd> again to configure, then <kbd>G</kbd> to generate the project.

Build CemrgApp by moving to the build directory and run `make`, 
use the `-j<n>` flag where `<n>` is the number of processors to 
build the application with: 

```bash
cd $CEMRG_BUILD
make -j4
```

**Be patient!** The build takes a long time, especially the first time.


> If you run into problems, consider checking the [**Known Issues**](https://github.com/OpenHeartDevelopers/CemrgApp/wiki/Known-Building-Issues) page. 


## Appendix. CMake configuration in Windows
In the CMake UI, add a new variable by pressing the _plus_ button (+) 
and setting the `CMAKE_PREFIX_PATH` to `$QT/5.12.10/msvc_17`. 



