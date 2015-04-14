Page About Filesystem in Userspace: what it is, how it works and what operations have to be implemented.

# Overview #
From the [wiki](https://en.wikipedia.org/wiki/Filesystem_in_Userspace): Filesystem in Userspace (FUSE) is an operating system mechanism for Unix-like computer operating systems that lets non-privileged users create their own file systems without editing kernel code. This is achieved by running file system code in user space while the FUSE module provides only a "bridge" to the actual kernel interfaces.
The picture from the same page can help to understand it:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/08/FUSE_structure.svg/490px-FUSE_structure.svg.png)

So, in two words: we are provided with the abstract class with some methods that have to be implemented and mount("/path/to/folder") method. When we run it, the kernel knows, that if user goes to the "/path/to/folder" directory, it needs not to ask HDD about it, but rather our code by invoking appropriate methods.

Please check the HelloFS.java (not yet uploaded), which I extended with my comments.

# Basic Operations #

# Data Structures #

# Advanced Operations #
