Features that need to be implemented for the final product (and translated to user stories for the scrum process).

***

## Filesystem operations
* Add
* Modify
* Delete
* Read
* Move

## Filesystem features
* Files are organised in a tree like structure (directories) and stored in blocks of a fixed size that are distributed redundantly throughout the P2P network.

## Node features
* Participate as a storage peer to store blocks.
* Mount file system with [FUSE](/Resources#fuse). This could be optional, so that Nodes can participate as a storage to store blocks without actually mounting and accessing the file system.
* Conflict resolution strategy (vDHT will be discussed in lecture 6, on 24.03.2015)