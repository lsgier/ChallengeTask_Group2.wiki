#User Stories

The following is a list of user stories, which can later be added to the product backlog.

+ As a user of the P2P-Filesystem, I don't want the system to have a central element, so that I do not have a single point of failure.
+ As a user of the P2P-Filesystem, I want a structured overlay network for the P2P system, so that I have good performance regarding network bandwith and also scalability.
+ As a user of the P2P-Filesystem, I want to be able to add peers to the network and have scalability, so that if I reach memory limit I can just add more peers.
+ As a user of the P2P-Filesystem, I want the P2P system to be robust, so that I can remove nodes without crashing the system.
+ As a user of the P2P-Filesystem, I want the filesystem to support the following operations: Create, modify, delete, and read, so that I can abstract the fact that I have a P2P system and use this filesystem like any other filesystem.
+ As a user of the P2P-Filesystem, I want the filesystem to be mountable with FUSE, so that I can have the whole filesystem in userspace.
+ As a user of the P2P-Filesystem, I want the filesystem to support a consistency model, so that I can resolve conflicts.