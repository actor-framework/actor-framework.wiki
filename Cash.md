C++ Actor Shell (i.e., Cash) is a client of CAF's [[Debugging Tools|Debugging Tools]]. It's a shell based on [libedit](http://thrysoee.dk/editline/) and [SASH](https://github.com/Neverlord/sash). 
* [[Get Sources & Install| Cash#get-sources--install]]
* [[Dependencies| Cash#dependencies]]
* [[Concept | Cash#concept]]
* [[Start Cash | Cash#start-cash]]
* [[Commands Global | Cash#commands-global]]
* [[Commands Node |  Cash#commands-node]]
* [[Example Session | Cash#example-session]]
* [[Sending Messages | Cash#sending-messages]]
* [[How to use Scripts | Cash#how-to-use-scripts]]

### Get Sources & Install
You can find a full tutorial to download and install CAF at [[Get CAF|Get CAF]]. Make sure you have all [[dependecies|Cash#dependencies]] and these submodules:
* `libcaf_riac`
* `nexus`
* `cash`

In case you don't have these, have a look at [[Get CAF|Get CAF]]. 

### Dependencies
Please download and install:
* [libedit](http://thrysoee.dk/editline/)

Note: *Some Linux distributions are shipped with editline. To check if its already installed use:
`ldconfig -p | grep -e libedit -e editline`*

### Concept
Your application is a [[Probe|RIAC#probe]] and can be identified by a node-id. This node-id has the following format: `host-id:process-id` (e.g. `afafafafafafafafafafafafafafafafafafafaf:4242`).
Before you start the shell you need to give it an IP and a port of the [[Nexus|Nexus]]. After successful connection the shell is in global-mode. With the command `change-node <node-id>` you can switch into node-mode. The node-mode allows you to get information about Probes and interact with them.


### Start Cash
On start cash connects to a running nexus. Therefore you need to pass the cash IP and port of the nexus.
* `./cash --caf-nexus-host=<nexus-ip> --caf-nexus-port=<nexus-port>`
* `./cash -H <nexusip> -p <nexus-port>`

For example we connect to a Nexus running on same device on port 8600:
`./cash --caf-nexus-host=localhost --caf-nexus-port=8600`

Note: *You need a running [[Nexus|Nexus]] before you can start the shell.*

### Commands Global
    quit         terminates the whole thing
    echo         prints its arguments
    clear        clears screen
    sleep        sleep for n milliseconds
    help         prints this text
    all-routes   prints all direct routes
    list-nodes   prints all available nodes
    mailbox      prints the shell's mailbox
    test         tests from_hostname
    test-nodes   loads static dummy-nodes
    change-node  switch between nodes
    dequeue      removes element from mailbox
    pop-front    removes oldest mailbox element
    await-msg    awaits and prints a message
 
### Commands Node
    whereami       prints current node
    leave-node     returns to global mode
    send           sends a message to an actor
    work-load      prints CPU load
    ram-usage      prints RAM usage
    statistics     prints statistics
    interfaces     prints all interfaces
    direct-routes  prints all connected nodes
    list-actors    prints all known actors


### Example Session
    $ list-nodes 
    hostname:312
    otherhostname
    hostname:45
    $ change-node hostname:45
    $ list-actors
     4
    $ send 4 @<>+@atom+@i32+@i32 ( 'plus', 10, 4 )
    $ await-msg
     @<>+@atom+@i32 ( 'result', 14 )
    $ direct-routes
    hostname:45 ->
     otherhostname,
     hostname:312
    $ quit

### Sending Messages
When you switched to a Probe with `change-node` you can send a message to actors running on this Probe.
To do this, simply use the command `send <actor-id> <message>`. You can get actor-ids with the command `list-actors`.

Please have a look at [libcaf_core/uniform_type_info_map.cpp](https://github.com/actor-framework/actor-framework/blob/master/libcaf_core/src/uniform_type_info_map.cpp) for an overview of messagetypes.

### How to use Scripts
Example session commands are queued in session.txt. You can run this script with `./cash --caf-nexus-host=localhost --caf-nexus-port=1337 < session.txt`. 

    session.txt
    -----------------
    list-nodes
    change-node c5c978f5bc5c7e4975e407bb03c751c9374480d9:1337
    list-actors
    send 4 @<>+@atom+@i32+@i32 ( 'plus', 10, 4 )
    await-msg
    quit

Note: *Right now you need to end your script with the command `quit`. If you don't your script won't terminate.*

### Bug report
Please report bugs and suggestions in CAF's [issue tracker](https://github.com/actor-framework/actor-framework/issues).
