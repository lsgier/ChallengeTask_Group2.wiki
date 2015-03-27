User Stories Update:

What we need is one (or several) user stories regarding the FUSE concept:

+ Getting to know the JNA software we use for mounting (https://github.com/EtiennePerot/fuse-jna)
+ Study the interfaces we need from fuse-jna
+ Build a prototype/demo filesystem for experimenting


#Epics (regarding requirements)

The following is a list of epics, which are split apart into user stories and which in turn form the backlog

+ As a user of the P2P-Filesystem, I want to be able to join the network as a peer, so that I can participate in the FS as an additional storage space.
+ As a user of the P2P-Filesystem, I want the P2P system to be robust, so that I can remove nodes without crashing the system.
+ As a user of the P2P-Filesystem, I want the filesystem to support the following operations: Create, modify, delete, and read, so that I can abstract the fact that I have a P2P system and use this filesystem like any other filesystem.
+ As a user of the P2P-Filesystem, I want the filesystem to be mountable with FUSE, so that I can have the whole filesystem in user space.
+ As a user of the P2P-Filesystem, I want the filesystem to support a consistency model, so that conflicts can be resolved.

#User Stories

The following is a list of user stories, which can later be added to the product backlog.

1 As a user of the P2P-Filesystem, I want to be able to join the network as a peer, so that I can participate in the FS as an additional storage space.
+ As a user of the P2PFS, I want to be able to bootstrap into the network, so that I know other peers and they also know me.

2 As a user of the P2P-Filesystem, I want the P2P system to be robust, so that I can remove nodes without crashing the system.
+ As a user of the P2PFS, I want the content to be replicated across several peers, so that the availability is ensured.

3 As a user of the P2P-Filesystem, I want the filesystem to support the following operations: Create, modify, delete, and read, so that I can abstract the fact that I have a P2P system and use this filesystem like any other filesystem.
+ As a user of the P2P-Filesystem, I want to be able to create files and directories, so that I can introduce new data in the tree.
+ As a user of the P2P-Filesystem, I want to be able to modify files and directories, so that I can change the content and the structure of the FS tree.
+ As a user of the P2P-Filesystem, I want to be able to delete files and directories, so that I can remove unnecessary entries.
+ As a user of the P2P-Filesystem, I want to be able to list the content of directories, so that I can traverse the tree.
+ As a user of the P2P-Filesystem, I want to be able to read the content of files, so that I can become wiser.

4 As a user of the P2P-Filesystem, I want the filesystem to be mountable with FUSE, so that I can have the whole filesystem in user space.

5 As a user of the P2P-Filesystem, I want the filesystem to support a consistency model, so that conflicts can be resolved.
+ As a user of the P2PFS, I want to be able to modify a file at the same time with another without creating conflicts, so that the content always remains consistent.