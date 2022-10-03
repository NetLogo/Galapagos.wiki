Make sure to understand the [[Technical Details]] before trying to build and run Galapagos.

Galapagos depends heavily on Tortoise to handle a lot of the work of running models, so to contribute changes for Galapagos often involves contributing a change for Tortoise as well.  As such the below instructions also include information on setting up the Tortoise repository, too.

# Installing

* Install a Java 17 JDK.  Any OpenJDK should work fine, or Oracle's if you prefer.  [Liberica's JDK is a fine choice](https://bell-sw.com/pages/downloads/) if you aren't sure which to choose.  
  * You need to make sure that you have the installed Java 17 in particular on your `PATH`.  Running `javac -version` at a command prompt or terminal should give the appropriate version.
* Install [SBT](http://www.scala-sbt.org/) (on Mac OS X: `brew install sbt`)
* Install [Node](https://nodejs.org/en/download/) and NPM (on Mac OS X: `brew install node` installs both).  At least Node.js 12 is required for Galapagos, 16 is recommended.
* Clone the Galapagos repository using `git clone https://github.com/NetLogo/Galapagos.git` and the Tortoise repository `git clone https://github.com/NetLogo/Tortoise.git`
  * If you intend to work in your own forked repositories, you can use those instead.

## Building and Running Galapagos

* In your terminal, navigate into the root of the Galapagos repository folder.
* You will need to run `yarn install` the first time after cloning to get the dependencies installed locally at the correct version.
  * If you don't do this, you may see an error like `/app/assets/javascripts/TortoiseJS/agent/component/widget.coffee:23: unexpected = ".updateWidgetValue": (_, { proxies = {}, triggers = {}, values = {}}) ->` - this is because the package we use for CoffeeScript has an older version than what might be installed on your system.  You must have npm or yarn install the correct version for Galapagos to use.
* Run the `sbt` command to start the build, test, and run tool.
* Run the command `run <desired port number>` (port number is optional, defaults to 9000)
* Open your browser and connect to the URL `http://localhost:<desired port number from above>`
  * __Note:__ This will take a while the first time you try to connect.  This is because Play does not compile up-to-date sources until they are requested.  (If you would like to force compilation ahead of time, you can use the `compile` command in the Play console.)  The upshot of this compilation strategy is that Play servers rarely need to be restarted during development, because Scala/Java/CoffeeScript sources are always recompiled when newer versions are available.

## Building Tortoise

To get Tortoise building and running, in case you're making changes to the NetLogo Web compiler or runtime simulation engine, check out the [steps for building and running on the Tortoise wiki](https://github.com/NetLogo/Tortoise/wiki/Building-and-Running).

## Next Steps

You should now be ready to make changes and see them when `run`ing Galapagos locally!  If you need to see results from a Tortoise change in Galapagos or you want to try fixing some issues or making some improvements be sure to read our [[Contributing]] guide.

### Dockerized

Here is a [community provided Docker file](https://github.com/yangboz/Galapagos/blob/master/Dockerfile) for easy build and deployment of Galapagos.  Please verify the file does what you'd like (and nothing else) before using, the CCL provides no guarantees for it.
