This page should give an overview over the architectural and design aspects of our project

##UML Diagram

[Basic UML Diagram](https://www.dropbox.com/s/6izszqmyiugjdmu/uml_diagram.pdf?dl=0)
This diagram isn't complete on purpose. The main goal is to show the basic structure and mainly the static view of the basic packages of the filesystem. More precise explanation follows below

##Packages
**group02**

This is the place for configurations, e.g. blocksize

**group02.fsstructure**

Consists of all entities belongig to the filesystem logic: Entry, Directory, File, Meta

**group02.controller**

The task of the controller classes is to navigate/modify/write/read etc. within the filesystem.
The _TreeController_ is mostly used to navigate within the directory tree while the _FileContentController_ is responsible for writing and reading to and from a file.

**group02.fuserunner**

This is the FUSE layer and basically the starting point of every operation. It is invoked by the user modifying the filesystem (via GUI or CLI). For example a user creates a new directors somewhere in the filesystem, the _mkdir(...)_ method is called which calls the responsible functions for handling the request in the _TreeController_.

**group02.helpers**

This is our TomP2P/DHT layer. It is only used and called from the controller classes. It is responsible to put data into the DHT and also fetching it.

**group02.prototype**

Our prototype and the entrypoint of our project, used for starting the bootstrap peer and any other peer.

## Operations (done by the controllers)
The filesystem operations (Create, Read, List Directory...) can be called from the **controller object**. The implementation of the FS operations follow the strategy pattern: The controller object stores objects which implement the operations and calls these operations when a FS operation from the controller is invoked. That way we have a very modular system and we can have multiple implementations of operations. To choose which implementation of an operation should actually be used, you just tell the controller object which operation objects to take.

Controllers get a reference to the local peer object upon instantiation to get access to the DHT.

The controller methods return directory or file objects (from the fsstructure package) or simple arraylists of names.

