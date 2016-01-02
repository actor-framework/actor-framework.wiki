# Redesigning BASP

The binary actor serialization protocol (BASP) currently handles:

* Connecting CAF nodes
* Update connections
* Remote spawn
* Message delivery


## Problem Space

Currently not well defined and before considering design options, let's take a look at the problems it should solve.


### Identifiers

* Unique for each actor and node
* Enough knowledge to send messages
* Independent of location
  * Transparent ID to locator mapping and updating
* Operational continuity during mobility
  * Mobility-transparent transport access
  * Handover management (i.e., continuity during 'physical' handover)
  * Mobility-tolerant fault detection and propagation
* Persistency after restart necessary or desirable?

### Routing & Forwarding

* What is the appropriate reachability model between actors?
  * Separate look-up (contact) procedures feasible between actors (incl. overhead)?
* Routing tables versus node mapping tables?
* If application-layer forwarding, how shall this behave? 
  * Information needed for debugging?

### Transport Layer

* Currently bound to TCP
  * Depends on reliability
  * Utilizes connection management
* Deployment-specific adaptation needed with
  * Compliance to restricted environments (e.g., http-tunneling)
  * NAT & Firewall traversal
* Widening application domains of CAF 
  * IoT scenarios: usually  UDP
  * Performance upscaling such as Datacenter TCP
* Security bindings, such as (D)TLS


### Access Control

* Connecting nodes using `publish` and `remote_actor` allows to exchange management messages that can be used to spawn or kill actors
* Three scenarios depending of network and node ownership
  * Trusted network and nodes
  * Untrusted network, trusted nodes
  * Untrusted network and nodes
* Restrict access of certain nodes (firewalling, brokers, ...)


### Stateless Communication

* Currently peer-wise connection state
  * Stateful session for remote actors (actor proxy per node)
  * Stateful transport connections
* Scalability in number of peers 
  * Limiting peerwise state  
  * Utilize network layer instead of do-it-yourself networking
    * BASP currently builds routing tables to relay communication between other nodes
  * Efficient (reactive ?) peer management
  * Robust communication w.r.t. network failures & intermittent connectivity 
  * Transactional message processing?
* Scalability in peer size
  * What are the minimal settings for constrained peers?
* Reliably detect node failures in reasonable time frame


### Flow and Congestion Control

* Identify reasonable mechanisms for inter-actor flow and congestion control 
* Define corresponding network signaling
* What does the BASPng protocol need to contribute?


### Efficiency
 
* Keep access location transparent 
  * Minimal overhead in the local (plain de-referencing)
  * Support end-to-end communication between actors in the global Internet
* Optimize inter-actor network communication
  * Addressing & meta data
  * Content organization

### Design & Deployment Guideline

* What shall be configurable, what is better implemented? 

### Usability

* Keep setup complexity low for end users
* Keep core components such as the middleman dependency-free
  * Extend current policy / module design for middleman
  * Follow the API for integrating ASIO backends for example
* Work "out of the box" for small to medium setups such as single-cluster setups
* Stay true to the "don't pay for what you don't use" philosophy of CAF