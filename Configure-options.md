# Configure options
The configure script has a lot of options which help you to customize your build. This is the list of all configure options. To print all available options to your terminal use `./configure --help`.

# under construction

###Build Options
* `--generator=GENERATOR` set CMake generator
* `--build-type=TYPE` set CMake build type (Default: `RelWithDebInfo`)
 * `Debug` debugging flags enabled
 * `MinSizeRel` minimal output size
 * `Release` optimizations on, debugging off
 * `RelWithDebInfo` release flags plus debugging
* `--build-dir=DIR` place build files in given directory (Default: `build`)
* `--bin-dir=DIR` executable directory (Default: `build/bin`)
* `--lib-dir=DIR` library directory (Default: `build/lib`)
* `--with-clang=FILE` path to clang++ executable
* `--with-gcc=FILE` path to g++ executable
* `--dual-build` build using both gcc and clang
* `--build-static` build as static and shared library
* `--build-static-only` build as static library only
* `--more-clang-warnings` enables most of Clang's warning flags

###Installation Directories

###Optional Features

###Disable Freatures

###Debugging

###Benchmark Suite Options
