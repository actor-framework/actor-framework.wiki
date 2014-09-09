Cash is a frontend of Libcafs [[Debugging Tools|Debugging Tools]]. It's a shell based on [libedit](http://thrysoee.dk/editline/) and [SASH](https://github.com/Neverlord/sash). 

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
You can find a full tutorial to download and install Libcaf and features at [[Get Libcaf|Get Libcaf]]. Make sure you have all [[dependecies|Cash#dependencies]] and these submodules:
* `libcaf_probe`
* `libcaf_probe_event`
* `nexus`
* `shell`

In case you don't have these, have a look in [[Get Libcaf|Get Libcaf]]. 

### Dependencies
Please download and install:
* [libedit](http://thrysoee.dk/editline/)

### Concept
When you start your application which is a [[Probe|Probe]], it can be identified by a node-id, which has this format: `parent-id@host-id` (e.g. `4234@afafafafafafafafafafafafafafafafafafafaf`). Before you start the shell you need to give the shell a IP and a port of a [[Nexus|Nexus]]. The shell connects to nexus and then you are located in global-mode. With the command `change-node <node-id>` you can switch into node-mode. The node-mode allows you to get information about Probes and interact with them.

### Start Cash
You need to start the [[Nexus|Nexus]] before you start the shell. When [[Nexus|Nexus]] is running start the shell with:
* `./cash --caf-nexus-host=<nexus-ip> --caf-nexus-port=<nexus-port>`. 

For example we connect to a Nexus running on same device on port 8600:
`./cash --caf-nexus-host=localhost --caf-nexus-port=8600`

### Commands Global
    quit
    echo
    clear
    help
    test-nodes - loads static dummy nodes
    list-nodes - lists all availabe nodes
    change-node - switch between nodes
    sleep - sleep for n milliseconds
    mailbox - prints the shell's mailbox
    dequeue - removes element from mailbox
    pop-front - removes oldest mailbox element
    
### Commands Node
    whereami - prints current node
    leave-node - returns to global mode
    work-load - prints CPU load
    ram-usage - prints RAM usage
    statistics - prints different information
    interfaces - prints all interfaces 
    send - sends a message to an actor
    list-actors - list all actors in Probe

### Example Session
    $ list-nodes 
     13787@c5c978f5bc5c7e4975e407bb03c751c9374480d9
    $ change-node 13787@c5c978f5bc5c7e4975e407bb03c751c9374480d9
    $ list-actors
     ?
    $ send 4 @<>+@atom+@i32+@i32('plus', 10, 4)
    $ await-msg
     ?
    $ quit

### Sending Messages
When you changed on a Probe with `change-node` you can send messages to actors running on this probe. To do this, simply use the command `send <actor-id> <message>`. You can get actor-ids with the command `list-actors`.

### How to use Scripts
Example session commands are queued in session.txt. You can run this script with `./cash --caf-nexus-host=localhost --caf-nexus-port=1337 < session.txt`. 

    session.txt
    -----------------
    list-nodes
    change-node 13787@c5c978f5bc5c7e4975e407bb03c751c9374480d9
    list-actors
    send 4 @<>+@atom+@i32+@i32('plus', 10, 4)
    await-msg
    quit

Note: *Right now you need to end your script with the command `quit`. If you don't your script won't terminate.*

### Bug report
Please report bugs and suggestions in libcafs [issues](https://github.com/actor-framework/actor-framework/issues) with a **@shell** tag.
