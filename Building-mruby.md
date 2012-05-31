Currently the mruby project provides two convenient ways to build mruby from source, a basic
Makefile structure for Unix-like systems, and a CMake-based build system for users wanting
multi-platform or cross compiling build support.

## Building with mruby's basic Makefile

_in process_

## Building with CMake

CMake is a cross-platform, open-source build system that uses "build generators" enable a project
to be built on a large number of platforms with a wide variety of toolchains.

CMake allows contributors and users to focus on what they _want_ to do rather than unnecessary
ceremony just to get a working build.

Projects benefit because busy contributors don't waste time creating and maintaining multiple
custom build scripts for the different platforms and toolchains. Users benefit because they quickly
get a usable build without wasting time trying to create build files tailored to the system and
toolchain they're most productive with.

**Prerequisites:**
* CMake 2.8.8, Bison, and a build toolchain on `PATH`
* CMake configuration and command line builds must be performed _outside_ the project root
  directory, e.g - the `build` subirectory. If you mistakenly ran `cmake` in the root
  dir, delete the generated `CMakeFiles/` directory and `CMakeCache.txt` file, `cd` to
  another dir (hint: the included `build` subdir), and run `cmake` again.

### Native builds from the command line

_in process_, see this [introductory post](http://jonforums.github.com/ruby/2012/05/09/cmake-prototype-for-mruby.html) in the interm.

### Cross compiled builds from the command line

_in process_, see this [basic cross compiling post](http://jonforums.github.com/ruby/2012/05/13/cross-compiling-mruby.html) in the interm.

### Native OS X builds from Xcode IDE

_in process_, do not edit source that's been copied into the build directory (**TODO** elaborate!)