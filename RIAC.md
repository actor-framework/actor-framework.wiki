Runtime Inspection and Configuration for CAF (RIAC) is a library for CAF's [[Debugging Tools]]. It contains:
* [[Probe | RIAC#probe]]
  * [[Get probe sources & install| RIAC#get-sources--install]]
  * [[Implement probes | RIAC#implement-probes]]
  * [[Start applications with probes | RIAC#start-applications-with-probes]]
* Message types which probes, nexus and debug-clients are sending
* Nexus proxy which is a backend for debug-clients 

## Probe
Probes are a part of CAF's [[Debugging Tools]]. Probes are already implemented, you can find a tutorial how to use Probes below.

### Get Sources & Install
You can find a full tutorial how to download and install CAF under [[Get CAF| Get CAF]]. Please use the command `sudo make install` to install the libraries. Make sure you got these submodules:
* libcaf_riac
* nexus 

Note: *Although Probes can run without a Nexus, it's quite useless to turn on Probes in your application without running a Nexus and a debug-client (e.g. [[Cash]]).*

### Using Probes
To use Probes you need to include `caf/all.hpp` and `caf/riac/all.hpp`. Furthermore the probe needs the IP and the port of the nexus. You are doing this by simply passing argc and argv to given function init, as you can see below.

    int main(int argc, char** argv) {
      riac::announce_message_types();
      riac::init_probe(argc,argv);

If you like to parse arguments, you can pass host and port as strings `riac::init_probe(host, port);`.

An example as implementation is given in [riac-demos](https://github.com/actor-framework/riac-demos) as [probed_calculator.cpp](https://github.com/actor-framework/probe-demos/blob/master/src/probed_calculator.cpp).

### Start applications with Probes
You need to start [[nexus]] before you start the application. 
* `./your_app --caf-nexus-host=<nexus-ip> --caf-nexus-port=<nexus-port>`

If you don't want to use a Probe you can start your application usually.
* `./your_app`

### Bug report
Please report bugs and suggestions in CAF's [issue tracker](https://github.com/actor-framework/actor-framework/issues).
