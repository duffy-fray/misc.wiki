Redis and device servers

$ keys *
This gives you a list of all keys.

$ keys device*
This give you a list of all keys with 'device' in them.  
One key will be "deviceServers"; this will hold each of the device servers as members.
There will also be a key for each device server.  These keys hold their respective devices as members.

Shit outta whack?
DEL deletes the key.  So $DEL "deviceServers" to remove the deviceServers key. And then $DEL each of the deviceServer|<IP>|<PORT> keys as well