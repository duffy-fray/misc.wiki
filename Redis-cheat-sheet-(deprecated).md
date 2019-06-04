# Is a device connecting to OvrC?
$ ssh build0
$ sudo redis-cli -h prodredis0.jmvmeo.ng.0001.use1.cache.amazonaws.com
$ keys deviceS*

now, for each key there, do a...
$ sismember sismember deviceServer|172.16.72.211|3001 D4:6A:91:32:F3:0A
where D4:6A:91:32:F3:0A is the mac of the device in question, and deviceServer|172.16.72.211|3001 is the key.


# Redis and device servers

Get a list of all keys (Don't do this in production!)

    $ keys *

Get a list of all keys with the word 'device' in them.

    $ keys device*
  
Of the returned keys, one key will be **"deviceServers"**; this key will hold each of the device servers as individual members.
There will also be a key for each device server (i.e. **"deviceServer|192.168.2.113|3001"**).  These keys hold their respective devices as members.

# Shit outta whack?
The _sledgehammer_ option is to delete all of the keys mentioned above, and then restart your local apps.

    $ DEL "deviceServers"
    $ DEL "deviceServer|192.168.2.113|3001"

A slightly more _tactical_ approach is to remove the specific keys and members we need gone.  We'll need to remove...

* The unused device server keys
* The unused device server members from the deviceServers key
* And the specific device members from the device server key that we're still using

Deleting the unused device server keys...

    $ DEL "deviceServer|192.168.2.113|3001"

Removing the unused device server members from the deviceServers key

    $ SREM "deviceServers" "deviceServer|192.168.2.113|3001"
Removing the specific device members from the device server key that we're still using

    $ SREM "deviceServer|192.168.10.345|3001" "00:00:00:00:00:03"


DEL deletes the key.  So $DEL "deviceServers" to remove the deviceServers key. And then $DEL each of the deviceServer|<IP>|<PORT> keys as well