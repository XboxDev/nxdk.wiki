This is part of the [[Getting Started]] guide. Please read the full guide if you have trouble.

---

You will need the following tools:
- GNU make
- [CMake](https://cmake.org/)
- [clang](http://clang.llvm.org/)
- [GNU bison](https://www.gnu.org/software/bison/) and [flex](http://flex.sourceforge.net/)
- [lld](http://lld.llvm.org/)
- [Git](http://git-scm.com/)

You will find platform specific instructions to install these below.


## Windows

### Option 1: Windows subsystem for Linux (Windows 10 only)

You will need the Windows Subsystem for Linux. If you haven't installed it yet, please follow this guide prior to start: https://docs.microsoft.com/it-it/windows/wsl/install-win10

The following assumes you've installed the base Ubuntu install image from the Microsoft Store. It's current version as of writing this is 18.04 which has the same install steps as a real Ubuntu image.

```
apt-get install build-essential cmake flex bison clang lld git
```

### Option 2: MSYS2

Install [MSYS2](http://www.msys2.org/)

In a MSYS2 MinGW64 Shell, run:

```
pacman -S make cmake git bison flex mingw-w64-x86_64-gcc \
mingw-w64-x86_64-llvm mingw-w64-x86_64-clang mingw-w64-x86_64-lld
```

> Using a regular MSYS2 shell will fail later on as the required building system is not supported there.


## macOS

On macOS with [Homebrew](http://brew.sh/), this should do the job (XCode ships with make and bison and flex):

```
brew install llvm cmake
```


## Linux

### Ubuntu

```
sudo apt-get install build-essential cmake flex bison clang lld git
```

On older versions of Ubuntu, you may need to install lld via a [LLVM nightly package](http://apt.llvm.org/) instead.

### Debian

```
sudo apt install build-essential cmake flex bison clang llvm lld git
```