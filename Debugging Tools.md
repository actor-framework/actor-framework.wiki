The following overview introduces the debugging tools of CAF.
* [[Probe|Probe]]
* [[Nexus|Nexus]]
* Debug-Clients (e.g., [[Cash|Cash]])

## Nexus
Nexus is a broker between Probes and debug-clients. It stores and forwards information, which it receives from [[Probes|Probe]].

## Probe
Probes are bound to nodes (i.e., applications using CAF). They are sending information about CPU-usage, RAM-usage, network-interfaces, in-going and out-going messages to a given Nexus. 

## Cash - Debug-Client
Cash (C++ Actor Shell) is a client for the debugging tools of CAF. This shell is based on [libedit](http://thrysoee.dk/editline/) and [SASH](https://github.com/Neverlord/sash). 
