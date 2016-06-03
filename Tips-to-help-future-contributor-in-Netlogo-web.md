#Tips Tips  

##Introduction  
Contributing in Netlogo and in Netlogo Web is interesting and fun.If you want to contribute to Netlogo Web and do not know how to begin with, get seated and follow this guide. Not withstanding this is just a version of what I experienced, if you have a better option or quicker method to achieve the same thing fill free to edit the wiki page  

The main technology used in Netlogo web is `JavaScript` and `Scala`.  

##Cloning
There are two repositories that you need to clone in order to start contributing in Netlogo web that is [Galapagos](https://github.com/NetLogo/Galapagos/) which is the client side of the application and the server side called [Tortoise](https://github.com/NetLogo/Tortoise/). You can have more information form [here](https://github.com/NetLogo/NetLogo/wiki/NetLogo-Web#development).  
So in order to contribute fork those two repositories and clone them.  

##Building and Running Galapagos
Move to your local repository using your terminal, run thee command `sbt` and after it has successfully finish, launch the application using `run <port number>`. The default port number is `port 9000`  

##Building Tortoise
Move to your local repository, fron your terminal run `./nightly.sh` to initialise your repository. This script runs on Travis and it might take time for it to completely run test, So can stop the execution after `10 minutes`, its up to you if you want it to completely run.  
After the script has finish executing launch SBT by running `./sbt`.  
**Note:**   
* Run `./sbt` and **NOT** `sbt`
* Make sure you have ownership to your local Tortoise repository.  
* If not run `sudo chown <your username> -R` to have ownership.  

##Changes in the Tortoise Repository
###Get new Tortoise version
You have made changes in the Tortoise repository and you want to run and visualize what you implementation does. In order to this:  
* Launch the SBT command as explained above.
* Run `publishLocalVersioned netLogoWeb`.
* Run `publishLocalVersioned tortoiseJVM`.  
This will publish the two Tortoise `.jar`s to your local `.jar` repository `(in ~/.ivy2)`, which will help do test.

###What next with the new version?
Copy the new version and paste in in `build.sbt` in the `Galapagos` directory where you see `val tortoiseVersion = "version"`  
It is important to note that, if you did not commit your work in the `Tortoise` repository, the version will be something like `1.0......-dirty`. So make sure to include `dirty` in your `build.sbt`  
 `

