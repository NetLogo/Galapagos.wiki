# Tips  

## Introduction

Contributing to NetLogo/NetLogo Web is interesting and fun.  If you want to contribute and do not know how to begin, just follow this guide.  Notwithstanding, this is just a version of what I (Elvine) experienced, so feel free to edit this page with any ideas of your own.

The main technology used in NetLogo Web is **JavaScript** and **Scala**.

## Cloning

There are two repositories that you need to clone in order to start contributing in NetLogo Web: [Galapagos](https://github.com/NetLogo/Galapagos/) which is the client side interface of the application, and the compiler/engine called [Tortoise](https://github.com/NetLogo/Tortoise/). You can find more information [here](https://github.com/NetLogo/NetLogo/wiki/NetLogo-Web#development).

So in order to contribute, fork those two repositories and clone them.  

## Building and Running Galapagos

`cd` into your local copy of the repository using your terminal, run the command `sbt`, and after it has successfully finished, launch the application with `run <port number>`.  The default port number is `port 9000`.

## Building Tortoise

`cd` into your local copy of the repository, and, from your terminal, run `./nightly.sh` to initialize your repository. This is the same script that runs on [Travis CI](https://travis-ci.org/) every time a commit is pushed.  You stop the execution after about **10 minutes** when first initializing the repo, but you can let all of the tests run to completion, if you have a couple of hours to spare.

After the script has finish executing, launch SBT by running `./sbt`.  

**Note:**   
  * Run `./sbt` and **NOT** `sbt`
  * Make sure you have read/write permissions to your local repositories
  * If you're unsure whether or not you have the necessary permissions, use `ls -l` to find out, and use `chown`/`chmod` to change the permissions as necessary.  For example, if you don't have ownership of your local copy of the repository, run `sudo chown <your username> -R` in the repository in order to take ownership.

## Changes in the Tortoise Repository

### Publish the New Tortoise Version

If you have made changes in the Tortoise repository and you want to try them out in the browser, do the following:

  * Launch the SBT command as explained above.
  * Run `publishLocalVersioned netLogoWeb`.
  * Run `publishLocalVersioned tortoiseJVM`.  

This will publish the two Tortoise `.jar`s to your local `.jar` repository (`~/.ivy2`), which will make them accessible to you in your local copy of Galapagos.

### What About Galapagos?

Copy the new version hash (from Git, or from the logs that print during `publishLocalVersioned`) and paste the hash in `build.sbt` in the `Galapagos` directory where you see `val tortoiseVersion = "version"`.
  
It is important to note that, if you did not commit your work in the `Tortoise` repository, the version will be something like `1.0......-dirty`. So make sure to include `dirty` in your `build.sbt`, in that case.