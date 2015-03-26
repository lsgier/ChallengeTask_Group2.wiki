#Epics

The following is a list of epics, which are split apart into user stories and which in turn form the backlog

1.  As a user of the P2P-Filesystem, I want to be able to join the network as a peer, so that I can participate in the FS as an additional storage space.
2. As a user of the P2P-Filesystem, I want the P2P system to be robust, so that I can remove nodes without crashing the system.
3. As a user of the P2P-Filesystem, I want the filesystem to support the following operations: Create, modify, delete, and read, so that I can abstract the fact that I have a P2P system and use this filesystem like any other filesystem.
4. As a user of the P2P-Filesystem, I want the filesystem to be mountable with FUSE, so that I can have the whole filesystem in user space.
5. As a user of the P2P-Filesystem, I want the filesystem to support a consistency model, so that conflicts can be resolved.

#User Stories

The following is a list of user stories, which can later be added to the product backlog.

+ As a user of the P2P-Filesystem, I want to be able to join the network as a peer, so that I can participate in the FS as an additional storage space.

-1.1. As a user of the P2PFS, I want to be able to bootstrap into the network, so that I know other peers and they also know me.
-1.2. 

+ As a user of the P2P-Filesystem, I want the P2P system to be robust, so that I can remove nodes without crashing the system.
2.1. As a user of the P2PFS, I want the content to be replicated across several peers, so that the availability is ensured.

+ As a user of the P2P-Filesystem, I want the filesystem to support the following operations: Create, modify, delete, and read, so that I can abstract the fact that I have a P2P system and use this filesystem like any other filesystem.
3.1. As a user of the P2P-Filesystem, I want to be able to create files and directories, so that I can introduce new data in the tree.
3.2. As a user of the P2P-Filesystem, I want to be able to modify files and directories, so that I can change the content and the structure of the FS tree.
3.3. As a user of the P2P-Filesystem, I want to be able to delete files and directories, so that I can remove unnecessary entries.
3.4. As a user of the P2P-Filesystem, I want to be able to list the content of directories, so that I can traverse the tree.
3.5. As a user of the P2P-Filesystem, I want to be able to read the content of files, so that I can become wiser.

+ As a user of the P2P-Filesystem, I want the filesystem to be mountable with FUSE, so that I can have the whole filesystem in user space.

+ As a user of the P2P-Filesystem, I want the filesystem to support a consistency model, so that conflicts can be resolved.
5.1. As a user of the P2PFS, I want to be able to modify a file at the same time with another without creating conflicts, so that the content always remains consistent.
