# Get Libcaf
### Get the Sources
Libcaf uses git submodules, so a usual `git clone` is enough if you want to use the library only. 

* git clone https://github.com/actor-framework/actor-framework.git

In case you wan't to use all extensions, you need to initialize and update the submodules. To do this use following commands:

* git submodule init ; git submodule update
* git submodule foreach git checkout master

If you want to use the C++ Actor Shell you need to get [`SASH`](https://github.com/Neverlord/sash) which is a submodule of the shell:

* cd shell
* git submodule init ; git submodule update

Futhermore the shell needs [`libedit`](http://thrysoee.dk/editline/).

### Install
If you don't want to use specific extensions you can simply delete the folder or specify with `./configure`, which don't have to be built. We recommend to keep `unit_testing`, `extensions` and of course `libcaf_core` and `libcaf_io`. 
* ./configure
* make

Optional last step is: 
* sudo make install