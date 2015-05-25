The TreeController class deals with traversing, viewing and modifying the file system tree structure. As mentioned in the section [Architecture](/lisgie/ChallengeTask_Group2/wiki/2 Architecture) the implementation of the TreeController follows the strategy pattern. The implementation differs from the conventional pattern in that the Controller Context does not only use an implemented strategy of the TreeController, but also of the FileContentController.  
This leaves the concrete implementation flexible and modular while at the same time providing a single class (the ControllerContext) which covers all the functionality needed by FUSE.

The TreeController covers the functionalities that are concerned with traversing, viewing and modifying the linked tree structure consisting of file and directory node objects stored in the DHT. It's methods are mainly invoked via FUSE entry points.  
It does not at all deal with actual file contents, i.e. "blocks".

### Functionality
The [TreeController interface](https://github.com/lisgie/ChallengeTask_Group2/blob/master/src/main/challengetask/group02/controllers/ITreeController.java) provides a clear overview of the functionality covered by the TreeController. While most methods are plain and simple, some may not be intuitively clear and others are of interest because of their implementation. These methods will be covered in detail below.

**`PathResolver.java:`   
Entry resolvePath(String path) throws IOException, ClassNotFoundException, FsException {...}**

resolvePath is part of the PathResolver class. 
This method expects an absolute path starting at the root ("/"). It returns the last element of this path. In our system, the root Entry node always has the key ZERO. First, this Directory Entry is downloaded from the DHT.  
The `path` string is split up into subpaths using the `java.nio.file.Path` class. The method iterates through this subpaths, always searching for the next child in the current Directory Entry.  
The current implementation uses a simple cache ([SimpleCache by Christian Schenk](http://www.christianschenk.org/blog/implementing-a-simple-cache-with-java/)) which is used to store previously resolved Entries with their whole path string as a key. Before anything else is done the cache is checked. The cache stores objects for a defined time.  
This cache is important in certain situations. When a new file is uploaded into our file system hundreds of Blocks might have to be written and uploaded. Because of the atomicity of adding one Block, for each Block the File Entry has to be downloaded from the DHT, modified, and uploaded again. If a File is deep in the file system tree this means at least one DHT request for each sub folder for each Block. With the cache the path to the file has to be resolved only about once per second (depending on the cache expiration time).

**public void renameEntry(String from, String to) throws ClassNotFoundException, FsException, IOException {...}**

Moving Entries, including whole subtrees, is simple and cheap in our system. The only thing that needs to be done is to add the pointer to the Entry which is moved to the new parent and then remve the pointer from the old parent. No actual data needs to be moved around in the DHT.  
The actual modification (downloading from the DHT, modifying and uploading again) is fully handled by the DHTPutGetHelper.