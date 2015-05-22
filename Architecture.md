This page should give an overview over the architectural and design aspects of our project

##UML Diagram

[Basic UML Diagram](https://www.dropbox.com/s/6izszqmyiugjdmu/uml_diagram.pdf?dl=0)
This diagram isn't complete on purpose. The main goal is to show the basic structure and mainly the static view of the basic packages of the filesystem. More precise explanation follows below

## Packages
* group02

Bla blah random edit

* group02.fsstructure
* group02.controller
* group02.fuserunner
* group02.helpers
* group02.prototype

### Operations (done by the controllers)
The filesystem operations (Create, Read, List Directory...) can be called from the **controller object**. The implementation of the FS operations follow the strategy pattern: The controller object stores objects which implement the operations and calls these operations when a FS operation from the controller is invoked. That way we have a very modular system and we can have multiple implementations of operations. To choose which implementation of an operation should actually be used, you just tell the controller object which operation objects to take.

Controllers get a reference to the local peer object upon instantiation to get access to the DHT.

The controller methods return directory or file objects (from the fsstructure package) or simple arraylists of names.

