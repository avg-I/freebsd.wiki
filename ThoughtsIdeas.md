### ZVOL <-> GEOM

ZVOL <-> GEOM interaction is not good now as zvol geom's `access` method has to perform I/O and thus drop `g_topology_lock` which horribly violates GEOM contact.

I see two approaches.  One I explored and it worked but it required a lot of effort to maintain:

1. take a hold of underlying dataset / objset when a zvol's geom is created
1. defer taking hold of the dataset / objset until the first I/O operation is performed to avoid going into ZFS internals (ZFS I/O) in `access` method