## Get the Sources

```
git clone https://github.com/actor-framework/actor-framework.git
cd actor-framework
git submodule init libcaf_opencl
git submodule update libcaf_opencl
cd libcaf_opencl
git checkout master
git pull

```

## First Steps

`libcaf_opencl` will be build with CAF per default if the submodule is loaded.