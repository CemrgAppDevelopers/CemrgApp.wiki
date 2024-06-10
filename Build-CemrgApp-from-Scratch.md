
This guide assumes you're only building, so you'll be cloning from the 
main CemrgApp repository. 
If you are contributing something, please follow the instructions laid out 
in the [corresponding wiki](https://github.com/OpenHeartDevelopers/CemrgApp/wiki/Contribute-to-CemrgApp),
which teaches you to fork CemrgApp to your account and guide you to 
branch off from `development`.

##### Table of Contents  
+ [Preliminaries](#preliminaries) 
+ [Clone the sources for MTIK and CemrgApp](#cloning) 
+ [Configuration and Building](#configuration)

<a name="preliminaries"/>

## Preliminaries 

In all cases, Git, CMake, and Qt are required. 
Installation changes depending on the operating system. 
Below are brief instructions for Ubuntu (and maybe other debian distros) 
and macOS. 

#### Linux (Ubuntu 18.04)
Do a `sudo apt update` before starting. 

**CMake > 3.22:** Download an appropriate version from 
[this website](https://cmake.org/download/). 

**Qt:** You need [version](https://download.qt.io/archive/qt/5.15/) `5.15.x`.
Install it (manually or via a package manager), then set
```bash
$QT=/path/to/Qt
```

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

#### macOS

(Note: Build instructions have been tested on Intel-based Macs.
There are known issues compiling some dependencies of CemrgApp
on Apple Silicon-based Macs.)

You need to install the command line tools `sudo xcode-select --install`. 
Use [homebrew](https://brew.sh) as your package manager. 

First, install current versions of git, cmake (v3.23 or newer) and Qt (v5.15.x)
```bash
brew install git cmake qt@5
export QT=$(brew --prefix)/opt/qt@5/
```

You also need to install other libraries:

```bash
brew install openlibm gmp libomp
export OpenMP_ROOT=$(brew --prefix)/opt/libomp
# brew link gmp # use this if it does not work
```

<a name="cloning"/>

## Clone the source code for MITK and CemrgApp 

[MITK](www.mitk.org) is a tool for image analysis and processing. 
We build CemrgApp as an _extension_ of MITK, keeping only the core 
modules and user interface bases, dispensing with everything else. 

Currently, CemrgApp is built on top of MITK v2022.10. 
Clone it with the following command: 

```bash
cd /path/to/work_dir
# Download mitk and CemrgApp
git clone --branch v2022.10 https://phabricator.mitk.org/source/mitk.git mitk
git clone --branch development https://github.com/OpenHeartDevelopers/CemrgApp.git cemrgapp
# Create build directory
mkdir build
# Set environment variables
export MITK_SOURCE=$PWD/mitk
export CEMRG_SOURCE=$PWD/cemrgapp
export CEMRG_BUILD=$PWD/build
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
ccmake -DCMAKE_PREFIX_PATH=$QT/5.15.13/gcc_64 $MITK_SOURCE
```

**macOS**
```bash
ccmake -DCMAKE_PREFIX_PATH=$QT $MITK_SOURCE
```
### Setting CMake variables

Press <kbd>C</kbd> to configure, then <kbd>E</kbd> when indicated. 
Press <kbd>T</kbd> to toggle `ON` the advanced configuration variables.
Modify the following: 

| Variable | Value | Operating system |
| -------- | -------- | -------- |  
| `BUILD_TESTING` | `OFF` | all |
| `CMAKE_BUILD_TYPE` | `Release` | all |
| `MITK_EXTENSION_DIRS` | `/path/to/work_dir/cemrgapp/CemrgApp` | all | 
| `MITK_BUILD_ALL_PLUGINS` | `ON` | all |
| `CMAKE_CXX_FLAGS` | `-isysroot /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk -I/usr/local/opt/libomp/include` | macOS |
| `CMAKE_C_FLAGS` | `-isysroot /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk -I/usr/local/opt/libomp/include` | macOS |

Press <kbd>C</kbd> again to configure, then <kbd>G</kbd> to generate the project.

Build CemrgApp by moving to the build directory and run `make`, 
use the `-j<n>` flag where `<n>` is the number of processors to 
build the application with, e.g.: 

```bash
cd $CEMRG_BUILD
make -j4
```

**Be patient!** The build takes a long time, especially the first time.


> If you run into problems, consider checking the [**Known Issues**](https://github.com/OpenHeartDevelopers/CemrgApp/wiki/Known-Building-Issues) page. 


## Appendix. CMake configuration in Windows
In the CMake UI, add a new variable by pressing the _plus_ button (+) 
and setting the `CMAKE_PREFIX_PATH` to `$QT/5.12.10/msvc_17`. 
