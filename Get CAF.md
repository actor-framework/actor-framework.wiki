Here you can find a tutorial how to download and install CAF.
* [[Get the Source | Get CAF#get-the-sources]]
* [[Build | Get CAF#build]]
* [[Install | Get CAF#install]]

### Get the Sources
Since CAF uses submodules a usual `git clone` is only enough if you want to use the **library only**:
* `git clone https://github.com/actor-framework/actor-framework.git`

There are different ways to get the sources. If you want **all submodules and libraries** use:
* `git clone --recursive https://github.com/actor-framework/actor-framework.git`

For a custom build get libraries only, `update` and `init` the submodules. That's quite easy:
* `git submodule init <submodule-name>`
* `git submodule update <submodule-name>`

If you want to use the C++ Actor Shell you need to get [SASH](https://github.com/Neverlord/sash) which is a submodule of the shell:
* `cd shell`
* `git submodule init ; git submodule update`

Futhermore the shell needs [libedit](http://thrysoee.dk/editline/).

### Build
If you don't want to use specific extensions you can simply delete the folder or specify with `./configure`, which don't have to be built. We recommend to keep `unit_testing`, `libcaf_core` and `libcaf_io`.
A summary of all [configure options](https://github.com/actor-framework/actor-framework/wiki/Configure-options) is available.
* `./configure`
* `make`
* `make test` (optional but recommended)

### Install
To install the headers and the compiled library just run
* `sudo make install`

To uninstall the headers and the library:
* `sudo make uninstall`

### Bug report
Please report bugs and suggestions in CAF's [issue tracker](https://github.com/actor-framework/actor-framework/issues).
