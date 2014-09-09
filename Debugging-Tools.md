This is a register of Libcafs Debugging Tools.
* [[Probe|Probe]]
* [[Nexus|Nexus]]
* Frontends (e.g. [[Cash|Cash]])

## Probe
Probes are bound to nodes, they are sending information about CPU-usage, RAM-usage, network-interfaces, in-going and out-going messages to given nexus. Nodes are applications using libcaf. 

## Nexus
Nexus is the middle man between Probes and frontends. It stores and forwards information it receives from [[Probes|Probe]].

## Cash - Frontend
Cash (C++ Actor Shell) is a frontend for Libcafs Debugging Tools. It's a shell based on [libedit](http://thrysoee.dk/editline/) and [SASH](https://github.com/Neverlord/sash). 