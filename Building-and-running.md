# Technical details

* Utilizes the Play 2 web framework
* Client side: Uses CoffeeScript to define client behavior, uses the Scala.js compiler to compile NetLogo code to JavaScript, and leverages HTML and CSS to define the visual structure

# Installing

* Install [Java 8 **JDK**](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (on Mac OS X: `brew cask install java`)
  * You need to make sure that you have Java 8 in particular on your `PATH`.  Otherwise, when you attempt to run SBT, you will get an error like `Unsupported major.minor version 51.0`.
* Install [SBT](http://www.scala-sbt.org/) (on Mac OS X: `brew install sbt`)
* Install [Node](https://www.npmjs.com) and [NPM](https://www.npmjs.com) (on Mac OS X: `brew install node` installs both)
* Optional: Install ImageMagick (on Mac OS X: `brew install imagemagick`)
* Clone the Galapagos repo

# Running Locally

* In your terminal, navigate into the root source folder and run the `sbt` command
* Run the command `run <desired port number>` (port number is optional, defaults to 9000)
* Open your browser and connect to the URL `http://localhost:<desired port number from above>`
  * __Note:__ This will take a while the first time you try to connect.  This is because Play does not compile up-to-date sources until they are requested.  (If you would like to force compilation ahead of time, you can use the `compile` command in the Play console.)  The upshot of this compilation strategy is that Play servers rarely need to be restarted during development, because Scala/Java/CoffeeScript sources are always recompiled when newer versions are available.