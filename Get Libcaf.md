### Get the Sources
Libcaf uses git submodules, so as usual `git clone` is enough if you want to use the library only.

* `git clone https://github.com/actor-framework/actor-framework.git`

In case you wan't to use all extensions, you need to initialize and update the submodules. To do this use following command:

* `git submodule init ; git submodule update`

If you want to use the C++ Actor Shell you need to get [SASH](https://github.com/Neverlord/sash) which is a submodule of the shell:

* `cd shell`
* `git submodule init ; git submodule update`

Futhermore the shell needs [libedit](http://thrysoee.dk/editline/).

To get all submodules initialized on clone just use:
* `git clone --recursive git@github.com:actor-framework/actor-framework.git`

### Build
If you don't want to use specific extensions you can simply delete the folder or specify with `./configure`, which don't have to be built. We recommend to keep `unit_testing`, `libcaf_core` and `libcaf_io`.
A summary of all configure options is available [here](https://github.com/actor-framework/actor-framework/wiki/Configure-options).
* `./configure`
* `make`
* `make test` (optional but recommended)

### Install
To install the headers and the compiled library just run
* `sudo make install`

To uninstall the headers and the library:
* `sudo make uninstall`