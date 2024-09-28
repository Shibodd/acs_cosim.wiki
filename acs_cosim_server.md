### Creating the patch
A patched executable was first crafted by hand using Ghidra.
`PhysicsDriveThread::run` was modified to remove all synchronization with the wall clock, and then replaced with synchronization based on Windows Events.

Finally `bsdiff`, a free utility from the [bsdiff project](http://www.daemonology.net/bsdiff/) available for installation on the Ubuntu APT repos, was used for creating the patch file.

### Applying the patch
The patch can be applied by using `bspatch`, another free utility from the [bsdiff project](http://www.daemonology.net/bsdiff/).