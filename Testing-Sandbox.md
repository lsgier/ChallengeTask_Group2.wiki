## Good News ##
Now we can use a sandbox for testing our FS.

The sandbox is nothing but a VirtualBox image, inside Debian 7 without any traces of UI. Allows to run several jars under different IP addresses. Easy to install and use.

### Installation ###
1. This is a VirtualBox image, virtualbox have to be installed (```sudo apt-get install virtualbox``` on linux, for Mac there are .dmg on [vb download page](https://www.virtualbox.org/wiki/Downloads) 
2. Download the image from google drive: [p2pSandbox.ova](https://drive.google.com/open?id=0B_8NzRSYN3mTalZjQURaRld1cHM&authuser=0)
3. Open VirtualBox, go to File -> Import Appliance and select the downloaded file.
4. Click Next, and set checkbox "Reinitialize the MAC..."
5. When it is added, right-click to newly added machine and go to Settings -> Shared Folders, there you'll see one, have to change the path (but leave the name and automount set to true). The path can be any folder on your local drive. It is needed only for one reason: will put the jar with the FS there.

Steps 3-5 can be repeated several times in order to get more machines. Each sandbox will require 2.5G of disk space and will occupy not more than 300M of RAM. Current network settings put host machine and all sandboxes into one network, so host can be an initial peer.

### Usage ###
1. Download the [p2pfs.jar](https://drive.google.com/open?id=0B_8NzRSYN3mTbE51VzUydHV3VGM&authuser=0) (!can be very, very old) or create one from the current code (```mvn clean compile assembly:single``` from /ChallengeTask_Group2, the compiled p2pfs.jar will be in target/
2. Copy this jar to the shared folder that was defined in step 5 of Installation.
3. If you know the "Host Key" can go to the next step. If no, can find it out in VirtualBox File -> Preferences -> Input -> Virtual Machine -> Host Key Combination. On linux it is usually a right Ctrl. The shortcut is needed to "escape" from the virtual machine.
4. Start the machine
5. Type p2p when login is asked, type p2p when password is asked
6. After successful login, type ```./run.sh challengetask.group02.fuserunner.Run```
7. Will see the message from fuse
8. Click Host Key + F2 (can have a lot of terminals with Host + F3 etc, the initial terminal is under Host + F1)
9. Login again as p2p with password p2p.
10. ```cd fuse```, ```dir```
11. If basic directory structure is shown then everything is OK.
12. Can continue playing with the machine or just close it (```su```, ```shutdown -h 0```).
13. The root password is just root :)
14. To find out the IP can run ```su```, ```ifconfig```, and somewhere there under eth0 section the IP will be written (same applies for the host machine, on ubuntu does not need root rights).

### How it works ###
Very simple.
p2pfs.jar which is inside /home/p2p folder is just a symlink to a jar from the shared folder.
run.sh starts the jar with the default mount point (/home/p2p/fuse) and the class that is passed as the only parameter.