The configure script has a lot of options which help you to customize your build. This is the list of all configure options. To print all available options to your terminal use `./configure --help`.

* [[Build Options| Configure options#build-options]]
* [[Installation Directories | Configure options#installation-directories]]
* [[Optional Features | Configure options#optional-features]]
* [[Disable Features | Configure options#disable-features]]
* [[Debugging | Configure options#debugging]]
* [[Benchmark Suite Options | Configure options#benchmark-suite-options]]
 
### Build Options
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
* `--more-warnings` enables most of Clang's/GCC's warning flags
* `--no-compiler-check` disable compiler version check
* `--warnings-as-errors` enables `-Werror`
* `--with-asio` use Boost.ASIO instead of the native IO backend

### Installation Directories
* `--prefix=PREFIX` installation directory (Default: `/usr/local`)

### Optional Features
* `--enable-perftools` build with Google perftools

### Disable Features
* `--no-memory-management` build without memory management
* `--no-examples` build without examples
* `--no-qt-examples` build without Qt examples
* `--no-protobuf-examples` build without Google Protobuf examples
* `--no-curl-examples` build without libcurl examples
* `--no-unit-tests` build without unit tests
* `--no-opencl` build without opencl
* `--no-nexus` build without nexus
* `--no-cash` build without shell (cash)
* `--no-benchmarks` build without benchmarks
* `--no-riac` build without riac

### Debugging
* `--with-runtime-checks` build with requirement checks at runtime
* `--with-log-level=LVL` build with debugging output
 * `ERROR`
 * `WARNING`
 * `INFO`
 * `DEBUG`
 * `TRACE`
* `--with-address-sanitizer` build with address sanitizer if available

### Benchmark Suite Options
* `--with-javac=File` path to java compiler
* `--with-java=FILE` path to java
* `--with-scalac=FILE` path to scalac executable
* `--with-erlc=FILE` path to erlc executable
* `--with-charmc=FILE` path to charm++ compiler
* `--with-salsa=FILE` path to salsa compiler