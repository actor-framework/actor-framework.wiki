Nexus is a part of CAFs [[Debugging Tools|Debugging Tools]]. It's the middle man between Probe and debug-clients (e.g. [[Cash|Cash]]). It stores and forwards information it receives from Probes.

* [[Get Sources & Install | Nexus#get-sources--install]]
* [[Start Nexus | Nexus#start-nexus]]

### Get Sources & Install
You can find a full tutorial to download and install CAF at [[Get CAF|Get CAF]]. Make sure you got these submodules:
* libcaf_probe
* libcaf_probe_event
* nexus
* debug-client ([[Cash|Cash]])

In case you don't have these have a look in [[Get CAF|Get CAF]].

### Start Nexus
The nexus is quite easy to start:
* `./nexus <port>`

*Note: Before you start your Probes, you need to start the Nexus.*
### Bug report
Please report bugs and suggestions in CAF's [issue tracker](https://github.com/actor-framework/actor-framework/issues).
