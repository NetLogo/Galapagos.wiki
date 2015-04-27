## Statically Served Galapagos Documentation
This page outlines how the static Galapagos generator works and outlines the procedure involved with serving tortoise statically from the Amazon CloudFront CDN. It shouldn't be too difficult to adapt the method of serving to fit other environments like an Apache/Nginx webserver, or another CDN.

### Architectural Overview
Galapagos-static depends on the scala.js tortoise artifact. It also depends on a new SBT Plugin `play-scrape`, which is in a private bitbucket repository pending a question on whether it should be a NetLogo or a private repository. Robert has the link and it will be provided upon request.

Play-Scrape is configured through the sbt settingKey `scrapeRoutes`, it looks like:
```scala
scrapeRoutes ++= Seq("/create-standalone", "/tortoise", "/model/list.json", "/model/statuses.json", "/netlogo-engine.js", "/netlogo-agentmodel.js", "/netlogoweb.js")
```
These are the routes that are scraped by default. The task that does the scrape is `scrapePlay`. After `scrapePlay` has been run, `target/play-scrape` will contain the contents of the scrape. This includes all assets that play would use, copied over to the appropriate relative path within the directory. This directory could be zipped or tarred for deployment, or just served from the directory as-is. Note that the play routes assume that the application is located at the server root. It is possible to change this by setting the value of `scrapeContext` in your sbt build-file, which will scope all routes and assets under the provided path. Example:
```scala
scrapeContext := "/sub/"
```

#### Potential Enhancements to the Scraper
The benefits of these enhancements should be weighed with respect to the cost of implementation and the expected length of service of Static NetLogo Web. If we're only going to be using NetLogo Web for a month while we get our feet under us, none of these are probably worthwhile. If we expect that time to be more than a year, perhaps a great many become worthwhile.
* Asset fingerprinting
* Ability to have tasks complete before rendering pages (for instance, the play onStart hooks)
* Ability to pre-render pages with given query-params and/or bodies
* Automatic zip/tar as part of sbt task
* Automatically gzip generated pages for reduced download footprint

* Ability to automatically upload generated files to appropriate server/service

### Operational  Overview

At present, the trial site is hosted on Amazon's CloudFront CDN at http://d2xmakc1cw1a80.cloudfront.net/ . CloudFront was chosen initially for its low, usage-based cost as well as Robert's familiarity with the Amazon system. It would be a suitable choice to use going into production, but we could just as easily serve from a different CDN, from the CCL's own web server, or from any number of hosting providers.

#### Amazon CloudFront administration

This section will do a brief walkthrough of some key tasks on Amazon. The site that cloudfront sources from is called an "Origin" and can be any site to which CloudFront has access. In our case, we have opted to use Amazon S3 for ease-of-setup, low-cost, and familiarity.

The first step is uploading files. From the Amazon dashboard, we choose S3, then navigate to the bucket which is serving as our origin, in this case "sample-cdn".
