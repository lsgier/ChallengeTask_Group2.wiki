Features that need to be implemented for the final product (and translated to user stories for the scrum process). --> see the "User Stories" page

***

(The following requirements are directly from the P2P website of the Challenge Task)

# Application Requirements

+ Decentralization and P2P mechanisms: The solution shall not contain any central elements (besides bootstrapping peers) and the solution shall be based on peer-to-peer mechanisms using a structured overlay network
+ Multiple Peers and Robustness: The solution shall enable access from multiple peers and the solution shall be robust against peer or link failure
+ Create, modify, delete, and read files that can be mounted via FUSE


## Filesystem operations
* Add
* Modify
* Delete
* Read
* Move

## Filesystem features
* Files are organised in a tree like structure (directories) and stored in blocks of a fixed size that are distributed redundantly throughout the P2P network.

## Node features
* Participate as a storage peer to store blocks. (not from p2p CT website)
* Mount file system with [FUSE](/Resources#fuse). This could be optional, so that Nodes can participate as a storage to store blocks without actually mounting and accessing the file system.
* Conflict resolution strategy (vDHT will be discussed in lecture 6, on 24.03.2015)