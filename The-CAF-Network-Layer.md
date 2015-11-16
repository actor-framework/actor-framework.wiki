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
  * Unique and persistent actor and node IDs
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
  * Security requirements such as (D)TLS
  * Performance upscaling such as Datacenter TCP
  


### Access Control

Access to BASP messages, i.e., by spanning an actor system to a mobile application, allows participants to kill actors anywhere in the system or spawn new ones. This can be prevented through defined interfaces such as brokers which cuts the whole system into multiple parts.

### Flow and Congestion Control
 * Identify reasonable mechanisms for inter-actor flow and congestion control 
 * Define corresponding network signaling 

### Stateless Communication

 * Currently peer-wise connection state
 * Scalability in # of peers 
   * Limiting peerwise state  
   * Utilize network layer instead of do-it-yourself networking (BASP currently builds routing tables to relay communication between other nodes)
   * Efficient (reactive ?) peer management
* Robust communication w.r.t. network failures & intermittent connectivity 
   * Transactional message processing ?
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