# Which operating system does this file system require?

- The Access Point and ShardFS client can run on Windows,Linux and Mac since they use Java's native methods.
- The Storage Nodes must run on Linux, preferably Ubuntu since they need `Samba` and also the `tree` command to function properly.

I recommend you use Linux for the Access Point as well if possible for performance reasons. It will run just fine on all OSs.

# Can it run on Android or IOS?
- I have no idea but given that it is java it might be able to work on Android.
- Probably not on IOS because of the language barrier. Perhaps make a wrapper for it?

# How are files saved?
- Files are saved in the Storage Node using Linux's path format. If you send a Windows/Mac path, it will be converted to a Linux path.
- When you download the file, the path is then converted to your local format e.g. Windows

# Why not make the Storage Node run on all OSs?
Too much work and honestly its not so difficult to set up an Ubuntu Virtual Machine to run the program. Also, I really wanted to use tree.