This is part of the [[Getting Started]] guide. Please read the full guide if you have trouble.

---

You will need the following tools:
- [make](https://www.gnu.org/software/make/)
- [CMake](https://cmake.org/)
- [clang](http://clang.llvm.org/)
- [flex](http://flex.sourceforge.net/) and [bison](https://www.gnu.org/software/bison/)
- [lld](http://lld.llvm.org/)
- [Git](http://git-scm.com/)

You will find platform specific instructions to install these below.

## Windows

### Option 1: Windows subsystem for Linux (Windows 10 only)
Make sure to install the **Windows Subsystem for Linux**.  
If you haven't installed it yet, you can follow **[Microsoft's guide](https://docs.microsoft.com/en-us/windows/wsl/install-win10)**. 
For installation instructions, refer to the instructions for Linux for the respective distribution.

### Option 2: MSYS2
Install **[MSYS2](http://www.msys2.org/)**.  
Open the **MSYS2 UCRT64** shell and install the packages.

```sh
pacman -S make git bison flex \
  mingw-w64-ucrt-x86_64-cmake \
  mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-llvm \
  mingw-w64-ucrt-x86_64-llvm-tools \
  mingw-w64-ucrt-x86_64-clang \
  mingw-w64-ucrt-x86_64-lld
```

You'll need to use the `MSYS2 UCRT64` shell when compiling the library or nxdk-powered applications.  
If you want to execute a command within a command line or PowerShell window, use the following command:

```bat
C:\msys64\msys2_shell.cmd -no-start -here -defterm -ucrt64 -c <command>
```

Make sure to replace `C:\msys64\` with the location of your MSYS2 installation, and `<command>` with the command you want to run, i.e `make`.  
Note that multiple arguments require you to put the entire command you're putting in place of `<command>` in quotation marks.

## macOS

You can install the prerequisites with **[Homebrew](http://brew.sh/)**, this should do the job (Xcode ships with `make`, `bison` and `flex`):

```sh
brew install cmake coreutils lld llvm
```

## Linux

### Ubuntu

```sh
apt install build-essential cmake flex bison clang lld git llvm
```

*Note: On older versions of Ubuntu, you may need to install lld via a **[LLVM nightly package](http://apt.llvm.org/)** instead.*  
*Note: On Ubuntu, LLVM 6 will not provide `llvm-lib` correctly. See https://github.com/XboxDev/nxdk/issues/196 for solutions.*

### Debian

```sh
apt install build-essential cmake flex bison clang llvm lld git
```
 
### openSUSE

```sh
zypper install make cmake clang bison flex lld git llvm-devel
```

### Alpine

```sh
apk add build-base cmake clang bison flex lld git llvm 
```

### Arch Linux

```sh
pacman -Syu --needed make cmake clang bison flex llvm lld git
```

Remember that, for Unix-based systems, you usually need root (or equivalent) permissions to install packages; either log in as root or use utilities like `sudo`.


## Next

Continue **[here](https://github.com/XboxDev/nxdk/wiki/Install-the-Toolchain)**