Currently the mruby project provides two convenient ways to build mruby from source, a basic
Makefile structure for Unix-like systems, and a CMake-based build system for users wanting
multi-platform or cross compiling build support.

## Building with mruby's basic Makefile

_in process_

## Building with CMake

CMake is a cross-platform, open-source build system that uses the concept of "build generators"
to efficiently enable a project to be built on a large number of platforms and a wide variety
of toolchains.

Projects benefit because busy contributors don't waste time creating and
supporting multiple custom build scripts for different platforms and different toolchains.
Project users benefit because they quickly get a usable build without wasting time trying to
create build files tailored to the system and toolchain their most productive with. CMake
enables contributors and users to focus on what they want rather than unnecessary ceremony.

**Prerequisites:**
* CMake 2.8.8, Bison, and a build toolchain on `PATH`
* CMake configuration and command line builds must be performed _outside_ the project root
  directory, e.g - the `build` subirectory. If you mistakenly ran `cmake` in the root
  dir, delete the generated `CMakeFiles/` directory and `CMakeCache.txt` file, `cd` to
  another dir (hint: the included `build` subdir), and run `cmake` again.

### Native builds

_in process_, see this [introductory post](http://jonforums.github.com/ruby/2012/05/09/cmake-prototype-for-mruby.html) in the interm.

### Cross compiled builds

_in process_, see this [basic cross compiling post](http://jonforums.github.com/ruby/2012/05/13/cross-compiling-mruby.html) in the interm.