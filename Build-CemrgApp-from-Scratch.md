This guide assumes you are either building CemrgApp without intending to make changes, or have write access to the CemrgApp repository.
In those cases, you can clone the main CemrgApp repository. 

If you want to contribute and don't have write access, please follow the instructions laid out in the [Contribute to CemrgApp](https://github.com/OpenHeartDevelopers/CemrgApp/wiki/Contribute-to-CemrgApp) page of this wiki, which teaches you to fork CemrgApp to your account and branch off from `development`.
 
#### Table of Contents  
+ [Preliminaries](#preliminaries) 
+ [Clone the sources for MTIK and CemrgApp](#cloning) 
+ [Configuration and Building](#configuration)
  
## Preliminaries
 
In all cases, Git, CMake, and Qt (Community Edition) are required. 
Installation changes depending on the operating system. 
Below are brief instructions for Ubuntu (which may also work for other Debian distros) and macOS.
 
We recommend using the latest versions of Qt that have been tested with CemrgApp.
On macOS, this is **Qt 5.15**, and on Ubuntu, **Qt 5.12**.
 
### Linux (Ubuntu 22.04)
 
Run `sudo apt update` before starting.
 
Install Git, CMake and (optionally, but highly recommended) the interactive CMake curses interface, CCMake:
```bash
sudo apt install -y git cmake cmake-curses-gui
```
Check that your version of CMake is > 3.22 using `cmake --version`.
 
You will need Qt v5.12.x. (These instructions were most recently tested with 5.12.10.)
Qt can be obtained in several ways:
- Using the [online installer](https://www.qt.io/download-qt-installer-oss)
- Downloading and running the [relevant file from the Qt archive](https://download.qt.io/archive/qt/5.12/5.12.10/)
- Using [aqt](https://aqtinstall.readthedocs.io/en/latest/), a third-part installation tool

Once installed, set an environment variable to point to Qt
```bash
export QT=<path-to-qt>
```
 
You also need other libraries:
```bash
sudo apt install -y mesa-common-dev libglu1-mesa-dev libtbb libfontconfig1 libxt-dev libtiff5-dev doxygen libtbb2 libqt5widgets5 libfreetype-dev libasound2-dev
```
 
Check your gcc version using `gcc --version`.
CemrgApp has been confirmed to work with **gcc v11** (the default in Ubuntu 22.04).
More recent versions may work, but have not been tested.
 
### macOS
 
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
Download the code and prepare for the build process with the following commands:
 
```bash
cd /path/to/work_dir
 
# Download MITK and CemrgApp
git clone --branch v2022.10 --depth 1 https://phabricator.mitk.org/source/mitk.git mitk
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
cmake -DCMAKE_PREFIX_PATH=${QT}/5.12.10/gcc_64 -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release -DMITK_BUILD_ALL_PLUGINS=ON -DMITK_EXTENSION_DIRS=${CEMRG_SOURCE}/CemrgApp $MITK_SOURCE
```
Alternatively, you can use CCMake to set the options via the interactive interface.
Run
```bash
ccmake -DCMAKE_PREFIX_PATH=$QT/5.12.10/gcc_64 $MITK_SOURCE
```
and set the remaining options using the CCMake user interface as described [below](#setting-cmake-variables).
 
**macOS**
```bash
ccmake -DCMAKE_PREFIX_PATH=$QT -DCMAKE_CXX_FLAGS="-isysroot /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk -I$OpenMP_ROOT/include" -DCMAKE_C_FLAGS="-isysroot /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk -I$OpenMP_ROOT/include" $MITK_SOURCE
```
 
### Setting CMake variables
 
Press <kbd>C</kbd> to configure, then <kbd>E</kbd> when indicated. 
Press <kbd>T</kbd> to toggle `ON` the advanced configuration variables.
Modify the following:
 
| Variable | Value |
| -------- | -------- |
| `BUILD_TESTING` | `OFF` |
| `CMAKE_BUILD_TYPE` | `Release` |
| `MITK_EXTENSION_DIRS` | `/path/to/work_dir/cemrgapp/CemrgApp` |
| `MITK_BUILD_ALL_PLUGINS` | `ON` |
 
Note that the variable `MITK_EXTENSION_DIRS` points to the `CemrgApp` folder which is **inside** the `CemrgApp` repository.
 
Press <kbd>C</kbd> again to configure, then <kbd>G</kbd> to generate the project.
 
Build CemrgApp by running `make` from the build directory.
(Run `cd $C=BUILD` if you are not already in that directory.)
Using the `-j<n>` flag will speed up the build.
`<n>` is the number of processors to build the application with, e.g.:
 
```bash
make -j4
```
 
**Be patient!** The build takes a long time, especially the first time.
 
 
> If you run into problems, consider checking the [**Known Issues**](https://github.com/OpenHeartDevelopers/CemrgApp/wiki/Known-Building-Issues) page.
 
 
## Appendix. CMake configuration in Windows
In the CMake UI, add a new variable by pressing the _plus_ button (+) 
and setting the `CMAKE_PREFIX_PATH` to `$QT/5.12.10/msvc_17`. 