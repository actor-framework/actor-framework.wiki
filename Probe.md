Probes are a part of Libcafs [[Debugging Tools|Debugging Tools]]. 

* [[Get Sources & Install| Probe#get-sources--install]]
* [[Implement Probes | Probe#implement-probes]]
* [[Start applications with Probes | Probe#start-applications-with-probes]]

### Get Sources & Install
You can find a full tutorial how to download and install Libcaf and features at [[Get Libcaf | Get Libcaf]]. Please use the command `sudo make install` to install the libraries. Make sure you got these submodules:
* libcaf_probe
* libcaf_probe_event
* nexus 

Note: *Although Probes can run without a nexus, it's quite useless to implement Probes in your application without running a Nexus with a frontend (e.g. [[Cash|Cash]]) after all.*

### Implement Probes
To use Probes you need to include `caf/all.hpp`, `caf/probe/all.hpp` and `caf/probe_event/all.hpp`. Furthermore you need to initialize the probe with arguments. You are doing this by simply passing argc and argv to given function init, as you can see below.

    int main(int argc, char** argv) {
      probe_event::announce_types();
      probe::init(argc,argv);

An example as implementation is given as [probed_calculator](https://github.com/actor-framework/probe-demos/blob/master/src/probed_calculator.cpp).

### Start applications with Probes
You need to start [[Nexus|Nexus]] before you start the application.
* `./your_app --caf-nexus-host=<nexus-ip> --caf-nexus-port=<nexus-port>`

### Bug report
Please report bugs and suggestions in libcafs [issues](https://github.com/actor-framework/actor-framework/issues) with a **@Probe** tag.
