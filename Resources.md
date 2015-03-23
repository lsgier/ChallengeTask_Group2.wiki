This page is intended to be a collection of links and descriptions for the frameworks that we need to use. 

## FUSE
* http://fuse.sourceforge.net/
* Develop your own filesystem with FUSE: http://www.ibm.com/developerworks/linux/library/l-fuse/
* Binding Java<->FUSE: https://github.com/EtiennePerot/fuse-jna
* http://fuse-j.sourceforge.net/ This would be another Java binding for FUSE, but seems outdated

##P2P Filesystems, Research Paper

* http://webdocs.cs.ualberta.ca/~paullu/C605/mammoth.TR-2003-11.pdf
This looks very promising. Instead of coming up with our own design/architecture, we might be able to adapt the design principles from this paper. Then we can use the FUSE API (see links above) and implement the design principles with TomP2P, which is basically just working on top of it.
* http://www.disco.ethz.ch/lectures/ws0304/seminar/materials/geissbuehler_slides.pdf
This slides are from ETH, they employ Chord as P2P algorithm

There are also some more papers regarding P2P filesystems, but I think these two provide a solid foundation.

## TomP2P

## GitHub




