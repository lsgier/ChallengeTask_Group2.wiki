##UML Diagram
Here is a link to the diagram:  

https://drive.draw.io/#G0B_8NzRSYN3mTZVZjeEQ3b2t6MEE

***


## Packages
* FS Structure
* Controller

### Operations (done by the controllers)
The filesystem operations (Create, Read, List Directory...) can be called from the **controller object**. The implementation of the FS operations follow the strategy pattern: The controller object stores objects which implement the operations and calls these operations when a FS operation from the controller is invoked. That way we have a very modular system and we can have multiple implementations of operations. To choose which implementation of an operation should actually be used, you just tell the controller object which operation objects to take.

Controllers get a reference to the local peer object upon instantiation to get access to the DHT.

The controller methods return directory or file objects (from the fsstructure package) or simple arraylists of names.

