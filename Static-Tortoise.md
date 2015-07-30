## Statically Served Galapagos Documentation
This page outlines how the static Galapagos generator works and outlines the procedure involved with serving tortoise statically from the Amazon CloudFront CDN. It shouldn't be too difficult to adapt the method of serving to fit other environments like an Apache/Nginx webserver, or another CDN. The code that this page documents is currently found on the [static-site](https://github.com/NetLogo/Galapagos/tree/wip-static-site) branch.

### Architectural Overview

Galapagos-static depends on the scala.js tortoise artifact. It also depends on [an SBT plugin for scraping Play applications to static files](https://github.com/NetLogo/Play-Scraper).

Play-Scrape is configured through the sbt settingKey `scrapeRoutes`, it looks like:
```scala
scrapeRoutes ++= Seq("/create-standalone", "/tortoise", "/model/list.json", "/model/statuses.json", "/netlogo-engine.js", "/netlogo-agentmodel.js", "/netlogoweb.js")
```
These are the routes that are scraped. The task that does the scrape is `scrapePlay`. After `scrapePlay` has been run, `target/play-scrape` will contain the contents of the scrape. This includes all assets that play would use, copied over to the appropriate path within the directory. This directory could be zipped or tarred for deployment, or just served from the directory as-is.

Note that the play routes assume that the application is located at the server root. It is possible to change this by setting the value of `scrapeContext` in your sbt build-file, which will scope all routes and assets under the provided path. Example:
```scala
scrapeContext := "/sub/"
```

The scraper assumes that the asset paths are relative. To use `absoluteURL`, you will need to provide the scraper with a domain name, like this:
```scala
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

The first step is uploading files. From the Amazon dashboard, we choose S3 and navigate to the bucket which is serving as our origin, in this case "sample-cdn". Once in the bucket, we can choose Actions -> Upload, and upload files (including directories). Once the files have been uploaded, we select them and choose Actions -> Make Public, which allows them to be accessible to CloudFront. For files with an extension, S3 will guess the appropriate mime type; if a file doesn't have an extension, a mime-type needs to be set. We click on an uploaded file ("create-standalone", for instance, is an html page, even though it lacks the html extension), choose Properties -> Metadata and next to the key `Content-Type` we enter `text/html; encoding=utf-8`. 

Once we've uploaded files, if there are any that have the same name but different content since we've last deployed, we need to invalidate the CloudFront cache. We do this by returning to the Amazon menu and selecting "CloudFront" and choosing the appropriate distribution - the one with sample-cdn as origin in this case. Clicking on the origin ID, we choose the "invalidations" tab and choose "Create Invalidation". We then enter in the path of the object we want to invalidate - `/create-standalone` in this case - and choose invalidate. Note that if multiple files have changed, they can (and should) all be invalidated at once. Invalidations take several minutes to propagate, so be aware that the experience may be inconsistent during this time.

We also want to collect information about site use from time to time. Within our CloudFront distribution, we can choose "Usage" in the left-hand bar to see a report on the number of requests per day. Choosing "Viewers", also in the left-hand bar, will enable us to see data about user browsers, devices, operating system, and country. For data preservation, we have also configured CloudFront to log to a separate s3 bucket, named `ssl-cdn-logs` in this case. In the bucket we find a bunch of gzipped log files that can be used to track requests.

This has been a very cursory overview. For more information, see Amazon's documentation on [CloudFront](http://aws.amazon.com/documentation/cloudfront/) and [S3](http://aws.amazon.com/documentation/s3/). If you would like to login and take a look around for yourself, Robert can provide credentials.

### Remaining Work

* Per Uri, we are still waiting on a final decision about the URL for NetLogo Web.
* A final method needs to be chosen for hosting. If we're hosting on Amazon, a CCL Account (as opposed to a personal account) should be created for purposes of payment and administration.
* Feel free to add any additional items here.