## Good News ##
I've created a sandbox for testing our FS.
!!!IMPORTANT files are still being uploaded, so can just install the VirtualBox if it is not installed.

The sandbox is nothing but a VirtualBox image, inside Debian 7 without any traces of UI. Allows to run several jars under different IP addresses. Easy to install and use.

### Installation ###
1. This is a VirtualBox image, so have to grab virtualbox (```sudo apt-get install virtualbox``` on linux, or go to [vb download page](https://www.virtualbox.org/wiki/Downloads)
2. Download the image from google drive: p2pSandbox.ova in our shared page
3. Open VirtualBox, go to File -> Import Appliance and select the downloaded file.
4. Next, and set checkbox "Reinitialize the MAC..."
5. When it is added, right-click to newly added machine and go to Settings -> Shared Folders, there you'll see one, have to change the path (but leave the name and automount set to true). The path can be any folder on your local drive. It is needed only for one reason: need to put the jar with the FS there.

Steps 3-5 can repeat several times. Each sandbox will require 2.5G of disk space and occupies not more then 300M of RAM. Current network settings put both your machine and all sandboxes into one network, so even if run only one sandbox will have two nodes.

### Usage ###
1. Download the [p2pfs.jar](drive.google.com) or create one from the current code (```mvn clean compile assembly:single``` from the /ChallengeTask_Group2, the compiled jar will be in target/p2pfs.jar
2. Copy this jar to the shared folder that was defined in step 5 of Installation.
3. If you know the "Host Key" can go to the next step. If no, can find it out in VB File -> Settings -> Input -> Virtual Machine -> Host Key Combination. On linux machines usually it is a right Ctrl. The shortcut is needed to "escape" from the virtual machine.
4. Start the machine
5. Type p2p when login is asked, type p2p when password is asked
6. After successful login, type ./run.sh challengetask.group02.fuserunner.Run
7. Will see the message from fuse
8. Click Host Key + F2
9. Login again as p2p with password p2p.
10. ```cd fuse```, ```dir```
11. If see something there then everything is OK.
12. Can continue playing with the machine or just close it.
13. The root password is just root :)
14. To find out the IP can run ```su```, type root password and then ```ifconfig```, and somewhere there under eth0 section the IP will be written (same applies for the host machine, on ubuntu does not need root rights).

### How it works ###
Very simple.
p2pfs.jar which is inside /home/p2p folder is just a symlink to a jar from the shared folder.
run.sh starts the jar with the default mount point (/home/p2p/fuse) and the class that is passed as the parameter.