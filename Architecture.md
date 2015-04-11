##UML Diagram
Here is a link to the diagram:
https://www.lucidchart.com/documents/edit/b5d7d556-6350-4a85-b977-0621cabf1439?

## Packages
* FS Structure
* Controller

### Operations
The filesystem operations (Create, Read, List Directory...) can be called from the **controller object**. The implementation of the FS operations follow the strategy pattern: The controller object stores objects which implement the operations and calls these operations when a FS operation from the controller is invoked. That way we have a very modular system and we can have multiple implementations of operations. To choose which implementation of an operation should actually be used, you just tell the controller object which operation objects to take.

