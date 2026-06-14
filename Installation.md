This article is aimed at downloading Hercules and any dependancies required to run it. In this article, you are expected to know basic file and program 
management of the OS you are attempting to run Hercules on. (Or use Google to search for the answers)

# System Requirements

Hercules runs on variety of 32-bit and 64-bit operating systems, including Windows, Linux and Unix. Hardware requirements are ones of typical server environment, whether virtual or dedicated

Hercules may also work on ARM64 and Apple Silicon although not officially supported

# Software Requirements

To run Hercules, the following software must be installed on the machine that will run Hercules:

## Linux and Unix based systems

The following software is necessary to build Hercules
- cmake
- you preferred build tools like gmake, make or ninja
- python3
- python3 virtual environment plugin
- you preferred compiler either gcc or clang, in-case of gcc also g++ shall be installed.

on Debian based distros you may easily install all of the required packages using either of the following commands depends on which compiler you prefer

gcc
```
sudo apt install make python3 python3-venv cmake gcc g++
```

clang
```
sudo apt install make python3 python3-venv cmake clang
```

## Windows

The following software is necessary to build Hercules

- Visual Studio 2022 with the following packages/options selected
    - Desktop Development with C++
    - MSVC v143 - VS 2022 C++ x64/x86 build tools
    - Windows 11 SDK
- cmake
- ninja
- python3

you can easily install cmake, ninja and python3 on windows using the `winget` package manager on windows using the following command in an elevated powershell.
```
winget install Ninja-build.Ninja cmake python3
```

# Preparing environment

Before we start building we need to setup a virtual environment for python and install conan2 this is our package manager for our C/C++ dependencies, by default we will have it saved to `.venv` directory in our root directory of hercules, this directory is ignored by default.

First run the following command in Hercules root directory
```
python3 -m venv .venv
```

then activate the environment

Unix-like
```
source .venv/bin/activate
```

Windows (Powershell)
```
.venv/Scripts/Activate.ps1
```

Windows (CMD)
```
".venv/Scripts/activate.bat"
```

Once your environment is activated, it's time to install conan.
```
pip install conan
```

# Running VS environment shell (Windows only)

Moving forward to compile on windows we need to use Visual Studio Native tools environment to run it search for `x64 Native Tools Command Prompt for VS 2022` under VS directory in start menu or through search feature, this will be done for 64bit builds if you wish for a 32bit bit build open `x86 Native Tools Command Prompt for VS 2022` instead then navigate to Hercules directory and enable python environment using the following command:

```
".venv/Scripts/activate.bat"
```

# Running CMake

Usually you'd need to only run cmake once similar to how you used to run `./configure` only once to configure the build system, cmake does the same pretty much, it also runs conan for us to download any packages we need to build Hercules.

with cmake we now expect to have a build directory and install directory for the build executables, plugins and dependencies the current default structure looks like the following:
```
- Hercules root directory
    - build
        - build directory and where we run build commands
    - bin
        - install directory where server executables, plugins and built dependencies are installed and ran from
```

our cmake also comes with the same options that were provided through `./configure` to pass an option to cmake add a new argument starting with `-D` following by option name and value for example `-DPACKETVER=20200101` to set `PACKETVER` option to `20200101`.

The following table contains full options list for cmake:
| Option                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Default value                                                 |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| MEMORY_MANAGER             | memory managers: none, builtin, memwatch, dmalloc, gcollect, bcheck                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | builtin                                                       |
| PACKETVER                  | Sets the PACKETVER define. (see src/common/mmo.h)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                               |
| CASHSHOP_PREVIEW_PATCH     | Enable Nemo patch ExtendCashShopPreview.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | OFF                                                           |
| OLD_CASHSHOP_PREVIEW_PATCH | Enable Nemo patch ExtendOldCashShopPreview.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | OFF                                                           |
| ENABLE_PACKETVER_RE        | Sets or unsets the PACKETVER_RE define - see src/common/mmo.h                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | OFF                                                           |
| ENABLE_PACKETVER_ZERO      | Sets or unsets the ENABLE_PACKETVER_ZERO define - see src/common/mmo.h                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | OFF                                                           |
| ENABLE_PACKETVER_AD        | Sets or unsets the ENABLE_PACKETVER_AD define - see src/common/mmo.h                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | OFF                                                           |
| ENABLE_PACKETVER_SAK       | Sets or unsets the ENABLE_PACKETVER_SAK define - see src/common/mmo.h                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | OFF                                                           |
| ENABLE_EPOLL               | use epoll(4) on Linux                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | OFF                                                           |
| OBFUSCATIONKEY1            | Sets the first obfuscation key (ignored unless the other two are also specified)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                               |
| OBFUSCATIONKEY2            | Sets the second obfuscation key (ignored unless the other two are also specified)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |                                                               |
| OBFUSCATIONKEY3            | Sets the third obfuscation key (ignored unless the other two are also specified)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |                                                               |
| ENABLE_GDB                 | Compiles with gdb specific optimzations for better debugging.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | OFF                                                           |
| ENABLE_LIBBACKTRACE        | Compiles with libbacktrace.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | OFF on non-linux ON on linux                                  |
| ENABLE_BUILDBOT            | Build bot specific code changes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | OFF                                                           |
| ENABLE_RDTSC               | Uses rdtsc as timing source

      Enable it when you've timing issues.

      (For example:  in conjunction with XEN or Other Virtualization mechanisms)

      Note:

        Please ensure that you've disabled dynamic CPU-Frequencys, such as power saving options.

        (On most modern Dedicated Servers cpufreq is preconfigured, see your distribution's

         manual how to disable it).

        Furthermore, If your CPU has built-in CPU-Frequency scaling features (such as Intel's

         SpeedStep(R)), do not enable this option. Recent CPUs (Intel Core or newer) guarantee

         a fixed increment rate for their TSC, so it should be safe to use, but please doublecheck

         the documentation of both your CPU and OS before enabling this option. | OFF                                                           |
| ENABLE_PROFILER            | Profilers: none, gprof                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | none                                                          |
| ENABLE_RENEWAL             | Enable renewal                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | ON                                                            |
| ENABLE_LTO                 | Enables or Disables Linktime Code Optimization                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | OFF                                                           |
| ENABLE_SANITIZE            | Enables sanitizer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | OFF                                                           |
| ENABLE_WERROR              | Enables warning as error                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | OFF                                                           |
| MAX_CONNECTIONS            | optionally set the maximum connections the core can handle                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Without epoll enabled, default: 1024. With epol enabled: 3072 |
| WITH_HTTP_PARSER           | select http parser. Allowed values: http-parser, llhttp                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | http-parser                                                   |
| ENABLE_TESTING             | Enables compiling and running of tests                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | OFF                                                           |
|                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                               |
| ENABLE_CLASSIC_AUTOSPELL   | Enables classic auto spell list                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | OFF                                                           |
|                            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |                                                               |


To configure cmake the first time with all default values you can run the following from Hercules root directory, you may pass `-G` option to define the preferred build tools in our case we will use ninja, and use the `-DCMAKE_BUILD_TYPE` option to decide if it's a `Release`, `Debug` or `RelWithDebInfo` build. generally speaking you want it `RelWithDebInfo` on production to aid a bit with debugging issues and `Debug` during development for best debugging capabilities.

```
cmake -B build -S . -DCMAKE_PROJECT_TOP_LEVEL_INCLUDES=cmake_modules/conan_provider.cmake -DCMAKE_BUILD_TYPE=Release -G Ninja
```

First run may take a long while which is okay, conan will be pulling decencies and compiling them for your system.

# Building

Once cmake is ran we now have our build files inside `build` directory, move to it and assuming you're using `ninja` build tools you may run `ninja all` or any specific targets like `ninja plugins` to build a specific part, you can know all the options from `ninja help` alternatively same commands would run with `make` if that's what you're using.

# Installing

Once compilation is done we need to install our executables, plugins and conan dependencies to their expected path under `bin` directory to do that run `ninja install`

# Running Hercules

You may now go back to Hercules root directory and run any server as `./bin/login-server` for example for login server, on windows you can run the bat scripts and on linux the `athena-start` and shell scripts are updated to run from this location
