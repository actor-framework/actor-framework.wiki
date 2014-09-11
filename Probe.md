Probes are a part of CAF's [[Debugging Tools]]. Probes are already implemented, you can find a tutorial how to use Probes below.
* [[Get Sources & Install| Probe#get-sources--install]]
* [[Implement Probes | Probe#implement-probes]]
* [[Start applications with Probes | Probe#start-applications-with-probes]]

### Get Sources & Install
You can find a full tutorial how to download and install CAF under [[Get CAF| Get CAF]]. Please use the command `sudo make install` to install the libraries. Make sure you got these submodules:
* libcaf_probe
* libcaf_probe_event
* nexus 

Note: *Although Probes can run without a Nexus, it's quite useless to turn on Probes in your application without running a Nexus and a debug-client (e.g. [[Cash|Cash]]) after all.*

### Using Probes
To use Probes you need to include `caf/all.hpp`, `caf/probe/all.hpp` and `caf/probe_event/all.hpp`. Furthermore you need to initialize the probe with arguments. You are doing this by simply passing argc and argv to given function init, as you can see below.

    int main(int argc, char** argv) {
      probe_event::announce_types();
      probe::init(argc,argv);

An example as implementation is given as [probed_calculator](https://github.com/actor-framework/probe-demos/blob/master/src/probed_calculator.cpp).

### Start applications with Probes
You need to start [[Nexus|Nexus]] before you start the application.
* `./your_app --caf-nexus-host=<nexus-ip> --caf-nexus-port=<nexus-port>`

### Bug report
Please report bugs and suggestions in CAF's [issue tracker](https://github.com/actor-framework/actor-framework/issues).
