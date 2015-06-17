# Technical details

* Utilizes the Play 2 web framework
* Server side: Uses Scala to interface with a 'NetLogo.jar' to provide headless workspaces
* Client side: Uses CoffeeScript to define client behavior, whilst using HTML and CSS to define the visual structure

# Installing

* [Obtain a release of Play 2](http://www.playframework.org/download) or simply [download SBT](http://www.scala-sbt.org/)
* Clone the Galapagos repo

# Running Locally

* In your terminal, navigate into the root source folder and run the `play` command
* Run the command `gen-config` and provide the requested configuration information
* Run the command `run <desired port number>`
* Open your browser and connect to the URL `http://localhost:<desired port number from above>`
  * __Note:__ This will take a while the first time you try to connect.  This is because Play does not compile up-to-date sources until they are requested.  (If you would like to force compilation ahead of time, you can use the `compile` command in the Play console.)  The upshot of this compilation strategy is that Play servers rarely need to be restarted during development, because Scala/Java/CoffeeScript sources are always recompiled when newer versions are available.

# "Official" test server

Currently, the official test server is hosted by [Linode](http://www.linode.com/), and is accessible [here](http://li425-91.members.linode.com:9000).

[[Interacting with the Linode Server]] has instructions for accessing the Play server and code running on the Linode instance.
