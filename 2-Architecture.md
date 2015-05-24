This page should give an overview over the architectural and design aspects of our project

##UML Diagram

[Basic UML Diagram](https://www.dropbox.com/s/6izszqmyiugjdmu/uml_diagram.pdf?dl=0)
This diagram isn't complete on purpose. The main goal is to show the basic structure and mainly the static view of the basic packages of the filesystem. More precise explanation follows below.

##Packages
**group02**

This is the place for configurations, e.g. blocksize.

**group02.fsstructure**

Consists of all entities that make up the filesystem logic and are stored in the DHT: Entry, Directory, File, Meta. Meta objects are not autonomously stored in the DHT but are a property of a Directory or a File object.
* Entry: This abstract superclass contains all the properties and functionalities that are shared by Directories and Files. Both Directories and Files are nodes in the filesystem and have the following properties: 
* * asdf

**group02.controller**

The task of the controller classes is to navigate/modify/write/read etc. within the filesystem.
The _TreeController_ is mostly used to navigate within the directory tree while the _FileContentController_ is responsible for writing and reading to and from a file.

**group02.fuserunner**

This is the FUSE layer and basically the starting point of every operation. It is invoked by the user modifying the filesystem (via GUI or CLI). For example a user creates a new directors somewhere in the filesystem, the _mkdir(...)_ method is called which calls the responsible functions for handling the request in the _TreeController_.

**group02.helpers**

This is our TomP2P/DHT layer. It is only used and called from the controller classes. It is responsible to put data into the DHT and also fetching it.

**group02.prototype**

Our prototype and the entrypoint of our project, used for starting the bootstrap peer and any other peer(s).

##Further design aspects
The implementation of the _TreeController_ follows the [Strategy Pattern](https://en.wikipedia.org/wiki/Strategy_pattern): The basic idea behind this approach is to keep the option open for other approaches of dealing with the filesystem. We were not sure whether caching will be needed at a later point and the strategy pattern allows us to just switch the implementation (one line of code change, instantiating the potential _CacheTreeController_ instead of the _TreeController_).
