Page About Filesystem in Userspace: what it is, how it works and what operations have to be implemented.
To learn about the methods that must be implemented go there [directly](#basic-operations).

**IMPORTANT**
On linux machine before running the fuse code:
```
sudo usermod -aG fuse your-username
sudo exec su -l $USER
```
And reboot the machine.

That will allow to run the actual code without root rights.

To run the fuse code (branch fuserunner), go to the project root and run
```
runner/run.sh /mount/point/dir
```
Or add the argument "/mount/point/dir" to the Run class and can run it from the IDE directly.
The line 1 will create the executable jar, the second one will run it with root rights.

By far works only under the root, but currently working on this. Have no idea how it will behave on OSX.
Mount dir will be created if it does not exist.

# Overview #
From the [wiki](https://en.wikipedia.org/wiki/Filesystem_in_Userspace): Filesystem in Userspace (FUSE) is an operating system mechanism for Unix-like computer operating systems that lets non-privileged users create their own file systems without editing kernel code. This is achieved by running file system code in user space while the FUSE module provides only a "bridge" to the actual kernel interfaces.
The picture from the same page can help to understand it:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/08/FUSE_structure.svg/490px-FUSE_structure.svg.png)

On the top left corner there's a user request for a content of /tmp/fuse, which goes to the glibc, and then to the kernel which invokes the fuse lib which goes up and finally ends up somewhere in the implementation of the FUSE interface. In our case, the FUSE-JNA system would be in between "./hello /tmp/fuse" and "libfuse" blocks. And yes, [https://en.wikipedia.org/wiki/Java_Native_Access](JNA) is a Java lib that allows to execute C code from Java.

So, in two words: we are provided with the abstract class with some methods that have to be implemented and mount("/path/to/folder") method. When we run it, the kernel knows, that if user goes to the "/path/to/folder" directory, it needs not to ask HDD about it, but rather our code by invoking appropriate methods. The example for such methods would be `public int readdir(final String path, final DirectoryFiller filler)` and `public int getattr(final String path, final StatWrapper stat)`. Most of the methods contain `String path` argument which is a normal path like `"/home/p2p/proj/readme.txt"`. Other arguments are often have to be "filled" with some values which will go to FUSE.

A short description of all the available methods can be found [here](https://metacpan.org/pod/Fuse) and [here](http://fuse.sourceforge.net/doxygen/structfuse__operations.html).

I uploaded **(not yet)** HelloFS.java, which I extended with my comments. It is the most basic implementation.

# Basic Operations #
All operations below are sorted by importance. The chapter Error Codes contains the description of the most relevant (for our project) errors.

## Reading the Directory Content ##
The method has got two arguments. First is traditionally the path, the second is the filler which we stuff with the names of children. Does not matter if it is a directory, file, simlink or a socket. It only needs the list of names.

```java
public int readdir(final String path, final DirectoryFiller filler){
    Entry[] entries = controller.getDirChildrenEntries(path);
    for (Entry entry : entries){        
        filler.add(entry.name); //entry.name is a standard java String
    }		
    return 0;
}
```
To know if the child is a file or a directory FUSE invokes 'getAttr()' on each entry, see the next section.

## Getting Entry Attributes ##
After directory content is read, this method is invoked.
```java
public int getattr(final String path, final StatWrapper stat)
{
    Entry entry = controller.getEntryByPath(path);
    if (entry != null) {
        if (entry.isDir()) stat.setMode(NodeType.DIRECTORY); //only that we have to know about dir
        else stat.setMode(NodeType.FILE).size(entry.size()); //also the size
	return 0; //all is OK
    }
    return -ErrorCodes.ENOENT(); //error, no such entry
}
```

## Reading File ##
For reading the file we provided with the path to the file fuse wants to read plus the buffer to stuff with data along with offset and size of the content to read.
```java
public int read(final String path, final ByteBuffer buffer, final long size, final long offset, final FileInfoWrapper info)
{       
    final String s = controller.readFile(path, offset, size); 
    buffer.put(s.getBytes());
    return s.getBytes().length;
}
```
So, the one thing to keep in mind is to have the ability to read not the whole content of the file, but rather the parts of it.

## Creating files and directories ##
Two methods work in a similar manner:
```java
public int create(final String path, final ModeWrapper mode, final FileInfoWrapper info)
{
   if (controller.fileExists(path)){
       return -ErrorCodes.EEXIST();
   } else {
       if (controller.createFile(path){
           return 0; //all is OK
       } else {
           return -ErrorCodes.ENOENT();
       }
   }
}

public int mkdir(final String path, final ModeWrapper mode){
    //works the same way as create()
    //have to check if dir already exists
    //create it
    //return 0 if all is OK, and error if something went wrong
}
```

## Removing and renaming ##
```java
//to delete file this method must be defined
public int unlink(final String path){
    //if (controller.deleteFile(path)) return 0;
    //else return appropriate error
}
//deleting directories
public int rmdir(final String path){
    //same as before
    //but have to remember that everything will be deleted recursively
}
//renaming is also simple
public int rename(final String path, final String newName){
    //controller.rename(path, newName);
    //return 0 if OK otherwise return appropriate error code.
}
```

# Error Codes #

# Data Structures #

# Advanced Operations #
