As mentioned in the section [Architecture](/lisgie/ChallengeTask_Group2/wiki/2 Architecture) the implementation of the TreeController follows the strategy pattern. The implementation differs from the conventional pattern in that the Controller Context does not only use an implemented strategy of the TreeController, but also of the FileContentController.  
This leaves the concrete implementation flexible and modular while at the same time providing a single class (the ControllerContext) which covers all the functionality needed by FUSE.

The TreeController covers the functionalities that are concerned with traversing, viewing and modifying the linked tree structure consisting of file and directory nodes stored in the DHT. It's methods are mainly invoked via FUSE entry points.  
It does not at all deal with actual file contents, i.e. "blocks".

### Functionality
The [TreeControllerStrategy interface](lisgie/ChallengeTask_Group2/blob/master/src/main/challengetask/group02/controllers/TreeControllerStrategy.java) provides a clear overview of the functionality covered by the TreeController. While most methods are plain and simple, some may not be intuitively clear and others are of interest because of their implementation. These methods will be covered in detail below.

`**Entry findEntry(String path) throws IOException, ClassNotFoundException, FsException {...}**`

