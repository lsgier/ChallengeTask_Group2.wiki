This page should give an overview over the architectural and design aspects of our project

##UML Diagram

[Basic UML Diagram](https://www.dropbox.com/s/6izszqmyiugjdmu/uml_diagram.pdf?dl=0)
This diagram isn't complete on purpose. The main goal is to show the basic structure and mainly the static view of the basic packages of the filesystem. More precise explanation follows below.

##Packages
**group02**

This is the place for configurations, e.g. blocksize.

**group02.fsstructure**

Consists of all entities that make up the filesystem logic and are stored in the DHT: Entry, Directory, File, Block, Meta. Meta objects are not autonomously stored in the DHT but are a property of a File object and store its information like modification date.
* `Entry`: This abstract superclass contains all the properties and functionalities that are shared by Directories and Files. Both Directories and Files are nodes in the filesystem and have the following properties: ID (location key in the DHT), Name, type (Directory or File), size (constant for Directories) and a dirtyBit. The dirtyBit marks Nodes as invalid for example as a result of a peer crashing while uploading a file. In the future a garbage collector running on each peer will periodically remove old, invalid Nodes. This functionality could be extended to allow time-based, self-destroying files.
* `Directory`: is a subclass of the Entry class. These objects store IDs (Number160 location keys) pointing to children nodes.
* `File`: also inherits from Entry class. When being modified a File object has the boolean ReadOnly set to true and also stores the ID of the modifying peer. Most importantly a File object stores a list of IDs (Number160 location keys) pointing the blocks stored in the DHT which contain the actual file content.
* `Block`: Like Files and Directories, Blocks are objects stored in the DHT. They hold the file content data and a corresponding checksum to avoid corrupt content. By splitting up file content data into chunks of a fixed size and storing them in individual Blocks in the DHT we ensure that regardless of how large files stored in our system are the load is evenly balanced throughout the peer to peer network.

**group02.controller**

The task of the controller classes is to navigate/modify/write/read etc. within the filesystem.
The [_TreeController_](/lisgie/ChallengeTask_Group2/wiki/4-TreeController) is mostly used to navigate within the directory tree while the [_FileContentController_](/lisgie/ChallengeTask_Group2/wiki/3-FileContentController) is responsible for writing and reading to and from a file.  

The controllers use the DHTPutGetHelper class to get and put objects from and to the TomP2P DHT. The methods from this helper class used by the controllers are more or less atomic so that they can be implemented with vDHT.

In case of failure, e.g. a method to add a child node was invoked on a path pointing to a file, the controllers throw exceptions corresponding with the failure. These exceptions (subclasses of FsException) are caught in the FuseRunner where they are translated to the corresponding FUSE Error Codes so that the user gets sees the right error message.

**group02.fuseimpl**

This is the FUSE layer and basically the starting point of every operation. It is invoked by the user modifying the filesystem (via GUI or CLI). For example a user creates a new directors somewhere in the filesystem, the _mkdir(...)_ method is called which calls the responsible functions for handling the request in the _TreeController_.

**group02.helpers**

This is our TomP2P/DHT layer. It is only used and called from the controller classes. It is responsible to put data into the DHT and also fetching it.

**group02.peer**

Consists of a single class, the entry point of the project, used for starting the bootstrap peer and any other peer(s).

##Further design aspects
The implementation of the _TreeController_ follows the [Strategy Pattern](https://en.wikipedia.org/wiki/Strategy_pattern): The basic idea behind this approach is to keep the option open for other approaches of dealing with the filesystem. We were not sure whether caching will be needed at a later point and the strategy pattern allows us to just switch the implementation (one line of code change, instantiating the potential _CacheTreeController_ instead of the _TreeController_).