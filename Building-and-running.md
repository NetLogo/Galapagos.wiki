Make sure to understand the [[Technical Details]] before trying to build and run Galapagos.  

Galapagos depends heavily on Tortoise to handle a lot of the work of running models, so to contribute changes for Galapagos often involves contributing a change for Tortoise as well.  As such the below instructions also include information on setting up the Tortoise repository, too.  

# Installing

* Install [Java 8 **JDK**](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (on Mac OS X: `brew cask install java`)
  * You need to make sure that you have Java 8 in particular on your `PATH`.  Otherwise, when you attempt to run SBT, you will get an error like `Unsupported major.minor version 51.0`.
* Install [SBT](http://www.scala-sbt.org/) (on Mac OS X: `brew install sbt`)
* Install [Node](https://nodejs.org/en/download/) and NPM (on Mac OS X: `brew install node` installs both)
* Optional: Install ImageMagick (on Mac OS X: `brew install imagemagick`)
* Clone the Galapagos repository using `git clone https://github.com/NetLogo/Galapagos.git` and the Tortoise repository `git clone https://github.com/NetLogo/Tortoise.git`
  * If you intend to work in your own forked repositories, you can use those instead.  

## Building and Running Galapagos

* In your terminal, navigate into the root of the Galapagos repository folder.
* You may need to run `npm install` the first time after cloning to get CoffeeScript installed locally at the correct version, especially if you've never cloned or built Galapagos before.  
  * If you don't do this, you may see an error like `/app/assets/javascripts/TortoiseJS/agent/component/widget.coffee:23: unexpected = ".updateWidgetValue": (_, { proxies = {}, triggers = {}, values = {}}) ->` - this is because the package we use for CoffeeScript has an older version than what might be installed on your system.  You must have npm install the correct version for Galapagos to use. 
* February 2018 bad package workaround.  The auto-prefixer package we use became corrupted on the repository we use.  It is only needed to do CSS compatibility fixes so it *shouldn't* hurt anything to have it off (just make sure not to include these changes in any commits).  While we wait for it to get corrected, here is a workaround to disable it:
  * Comment out [line 66](https://github.com/NetLogo/Galapagos/blob/master/build.sbt#L66) and [lines 70 to 78](https://github.com/NetLogo/Galapagos/blob/master/build.sbt#L70-L78) in `build.sbt`
  * Comment out [lines 24 and 26 in `project/plugins.sbt`](https://github.com/NetLogo/Galapagos/blob/master/project/plugins.sbt#L24-L26).  This should disable the troubled package, `sbt-autoprefixer`.  
* Run the `sbt` command to start the build, test, and run tool.  
* Run the command `run <desired port number>` (port number is optional, defaults to 9000)
* Open your browser and connect to the URL `http://localhost:<desired port number from above>`
  * __Note:__ This will take a while the first time you try to connect.  This is because Play does not compile up-to-date sources until they are requested.  (If you would like to force compilation ahead of time, you can use the `compile` command in the Play console.)  The upshot of this compilation strategy is that Play servers rarely need to be restarted during development, because Scala/Java/CoffeeScript sources are always recompiled when newer versions are available.

## Building Tortoise

* In your terminal, navigate into the root of the Tortoise repository folder.  
* To handle some submodule setup and other items, the easiest way is to run `./nightly.sh` to initialize your repository.
  * You stop the execution after about **10 minutes** when first initializing the repo, once you see test results start happening.  
* After the script has finish executing, launch SBT by running `./sbt`.  
  - Run `./sbt` and **not** `sbt`.  The `./sbt` shell script handles some pathing and other issues that you probably don't want to deal with.  

For more info on building and testing Tortoise, see [the Tortoise wiki](https://github.com/NetLogo/Tortoise/wiki).  

## Next Steps

You should now be ready to make changes and see them when `run`ing Galapagos locally!  If you need to see results from a Tortoise change in Galapagos or you want to try fixing some issues or making some improvements be sure to read our [[Contributing]] guide.  

### Dockerized

Here is a [community provided Docker file](https://github.com/yangboz/Galapagos/blob/master/Dockerfile) for easy build and deployment of Galapagos.  Please verify the file does what you'd like (and nothing else) before using, the CCL providers no guarantees for it.  