# Multiple machines
- Lets say you want to have one access point and many Storage Nodes to accompany it. For this you need to do the same things you did in the [basic tutorial](https://github.com/dpent/Shard-File-System/blob/main/README.md) and only change the cert and key pair. Simply get all of the IPs of the Storage Nodes and the Access Point and add them to the `validIps.txt` file.
- The layout should be one IP per line. Then execute the `generateCert.sh` script.
- Now, if you run the program normally, you should connect everything with ease just like you did when you only had one Storage Node.
- ***REMEMBER*** all of these nodes must be in the same network. Each Access Point and its cluster of Storage Nodes must be in the same LAN
- You can also have a client in each of these machines as well.
- Multiple clients at the same machine are allowed, multiple Access Points or Storage Nodes are not.
- You can run an Access Point and a Storage Node at the same machine.

# Connecting to the Access Point from a different network.
- You must make your router forward port 8887 to the Access Point machine.
- ***IP ADDRESSES ARE NOT ALWAYS THE SAME FOREVER***
- Then everything should work the same as before.