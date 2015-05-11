There are two types of runner scripts: local and standalone.
First one allows to run several instances of peers on the same IP using different port numbers, the second one is just standalone.

# 1. Build jar #
just type ```runner/mkjar.sh```
this will create the runnable p2pfs.jar inside /target dir

!!!IMPORTANT!!! for Eclipse users: I commented out ```<pluginManagement>``` closing and opening tags. That's fun, but this does not work with Intellij Idea (but needs to be there for Eclipse).

# 2. Local Peers #
First need to run master peer:
```runner/local-master.sh /mountpointroot```
After that can run additional peers:
```runner/local-additional.sh /mountpointroot PEER_NUMBER```
**/mountpointroot** will be a home directory for all mounted filesystems. It has to exist and it has to be empty. Inside this directory script will create following structure:
```/mountpointroot/master``` for master peer
and set of ```/mountpointroot/PEER_NUMBER``` dirs for each peer.
where PEER_NUMBER is an integer [1..99]

# 3. Standalone Peers #
```standalone.sh /mountpointroot [bootstrapIP]```
First run "server" without bootstrapIP param, after that for each peer have to specify this parameter.
!!!IMPORTANT!!! when running standalone version, script standalone.sh have to be in the same directory as p2pfs.jar.

# 4. Logging #
Application will also create log file in the same directory where p2pfs.jar is located. 
When running in local mode there will be several logs (master.peer.log and several PORT.peer.log) so each peer will have it's own log.
Standalone mode of course implies that only single instance of jar will be run.