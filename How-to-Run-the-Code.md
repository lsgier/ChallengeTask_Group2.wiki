This applies for the code in branch "dhtEntryHelper".
All operations do not require root rights and have to be run from project root dir.

The set of scripts allows to create as much peers as you want without using VirtualBox. The trick is to use different port numbers (all peers run on 127.0.0.1). Master will be assigned with port 4000 and all future peers will have 400+peer_number.

```mountpointroot``` which you will find in the instructions refers to the directory which will be the base path for all the mounted directories: master slave will get his ```/mountpointroot/master``` dir (will be created by the script), other peers will be mounted to ```/mountpointroot/peer#``` where # is a peer number. Directory creation and cleanup routine is handled by script. The only requirement is that /mountpointroot have to exist before running master on it.

For example: you create the directory ```/home/user/fusemount/``` and after run the scripts from steps below. Every time you see ```/mountpointroot``` as a parameter, type ```/home/user/fusemount```.

# 1. Build jar #
just type ```runner/mkjar.sh```
this will create the runnable p2pfs.jar inside /target dir

!!!IMPORTANT!!! for Eclipse users: I commented out ```<pluginManagement>``` closing and opening tags. That's fun, but this does not work with Intellij Idea (but needs to be there for Eclipse).

# 2. Run Master #
```runner/master.sh /mountpointroot```

# 3. Run Other Peers #
```runner/additional.sh /mountpointroot PEER#```
where PEER# is an integer [1..99]
- the code will not allow to run two peers with the same number
- the code will not allow to enter 0

The only problem is that master have to be running, there's no checks for that.

