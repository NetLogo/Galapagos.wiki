The Galapagos/Linode/Play server is accessible via browser [here](http://li425-91.members.linode.com:9000).  Should you seek to `ssh` into the server, you should ask Jason to create an account for you.  After that, the host that you will `ssh` into will be the following: `li425-91.members.linode.com`.  (A nicer name may be forthcoming.)

After `ssh`ing in, you'll probably want to connect to the primary Play server.  You are asked not to launch additional Play instances, though, since this Linode instance isn't exactly a beast of mythological proportions.  Instead, you should only really interact with the server that runs on port 9000.  The code that it references is in the directory `/usr/local/Galapagos`.  Run `sudo kill -9 $(cat RUNNING_PID);rm RUNNING_PID` to stop the running server.  You can find the server's log file at `./logs/application.log`.

To start the Play server anew, run `play start`.
