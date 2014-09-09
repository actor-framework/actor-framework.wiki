Nexus is a part of Libcafs [[Debugging Tools|Debugging Tools]]. It's the middle man between Probe and Frontends (e.g. [[Cash|Cash]]). It stores and forwards information it receives from Probes.

* [[Get Sources & Install | Nexus#get-sources--install]]
* [[Start Nexus | Nexus#start-nexus]]

### Get Sources & Install
You can find a full tutorial to download and install Libcaf and features at [[Get Libcaf|Get Libcaf]]. Make sure you got these submodules:
* libcaf_probe
* libcaf_probe_event
* nexus
* frontend ([[Cash|Cash]])

In case you don't have these have a look in [[Get Libcaf|Get Libcaf]].

### Start Nexus
The nexus is quite easy to start:
* `./nexus <port>`

*Note: Before you start your Probes, you need to start the Nexus.*
### Bug report
Please report bugs and suggestions in libcafs [issues](https://github.com/actor-framework/actor-framework/issues) with a **@nexus** tag.
