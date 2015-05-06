If I got that right, the dirtyBit is sort of a lock. When a big new file gets saved inside the FS, it can't be read until it's fully written.

Can I assume that this bit is set to false whenever a new file creation is in progress and set to true as soon as it is done? My worry was that I interfere with the vDHT logic. But I think that's not a problem, because there are still cases vDHT needs to cover which a simple lock like that cannot cover.

(Michi) I understand it the other way around. If dirty == true, then an entry is "dirty".

Another problem is atomicity of the dirtyBit check. We might run into race conditions. So a more sophisticated approach would be to use [locks](http://docs.oracle.com/javase/tutorial/essential/concurrency/newlocks.html)

(Get started with the [Dirty Bit](https://www.youtube.com/watch?v=JwQZQygg3Lk)