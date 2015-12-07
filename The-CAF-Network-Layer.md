# Redesigning BASP

The binary actor serialization protocol (BASP) currently handles:

* Connecting CAF nodes
* Update connections
* Remote spawn
* Message delivery


## Problem Space

Currently not well defined and before considering design options, let's take a look at the problems it should solve.


### Migration

* ID/Locator splitting needed with
  * Unique actor and node IDs
  * Is persistency necessary or desirable?
  * Transparent ID-Locator mapping + updating
  * Mobility-tolerant fault detection and propagation
* Operational continuity during mobility needed with
  * Mobility-transparent transport access
  * Handover management (i.e., continuity during 'physical' handover)


### Exchangeable Transport Layer

* Currently bound to TCP (utilizes connection management)
* Deployment-specific adaptation needed with
  * Compliance to restricted environments (e.g., http-tunneling)
  * NAT & Firewall traversal
* Widening application domains of CAF 
  * IoT scenarios: usually  UDP
  * Performance upscaling such as Datacenter TCP
* Security bindings, such as (D)TLS


### Access Control

Problem: Connecting nodes using `publish` and `remote_actor` allows each system to send BASP messages to the other. This includes messages to spawn and kill actors. There are three cases to consider:

* Trusted network and nodes
* Untrusted network, trusted nodes
* Untrusted network and nodes

Approaches:

* Brokers limit communication with untrusted nodes
* Firewall mechanism to filter messages from remote nodes


### Flow and Congestion Control

* Identify reasonable mechanisms for inter-actor flow and congestion control 
* Define corresponding network signaling
* What does the protocol have to contribute?


### Stateless Communication

* Currently peer-wise connection state
* Scalability in # of peers 
  * Limiting peerwise state  
  * Utilize network layer instead of do-it-yourself networking (BASP currently builds routing tables to relay communication between other nodes)
  * Efficient (reactive ?) peer management
  * Robust communication w.r.t. network failures & intermittent connectivity 
  * Transactional message processing?
* Scalability in peer size
  * What are the minimal settings for constrained peers?
* Reliably detect node failures in reasonable time frame


### Efficiency
 
* Keep access location transparent while sustaining minimal overhead in the local (plain de-referencing), but support end-to-end communication between actors in the global Internet
* Optimize inter-actor network communication
  * Addressing & meta data
  * Content organization


## User Experience / Setup Complexity

* Keep setup complexity low for end users
* Keep core components such as the middleman dependency-free
  * Extend current policy/module design for middleman
  * Follow the API for integrating ASIO backends for example
* Work "out of the box" for small to medium setups such as single-cluster setups
* Stay true to the "don't pay for what you don't use" philosophy of CAF