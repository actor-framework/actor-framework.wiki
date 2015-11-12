# Redesigning BASP

The binary actor serialization protocol (BASP) currently handles:

* Connecting CAF nodes
* Update connections
* Remote spawn
* Message delivery

## Problem Space

Currently not well defined and before considering design options, let's take a look at the problems it should solve.


### Mobility & Migration

* ID/Locator splitting needed with
  * Transparent ID-Locator mapping + updating
  * Mobility-tolerant fault detection and propagation
* Operational continuity needed with
  * Mobility-transparent access/transport 
  * Handover management (i.e., continuity during 'physical' handover)


### Exchangeable Transport Layer

IoT scenarios usually deploy UDP. An exchangeable transport layer makes transition and porting CAF to this environment easier.


### Access Control

Access to BASP messages, i.e., by spanning an actor system to a mobile application, allows participants to kill actors anywhere in the system or spawn new ones. This can be prevented through defined interfaces such as brokers which cuts the whole system into multiple parts.


### NAT / Firewall Traversal

Interesting for Internet-wide communication? Example: provider-wide NAT. 


### Stateless Communication

BASP currently builds routing tables to relay communication between other nodes.