The goal of the NetLogo Web release process is to give a single source of truth for end-user information on release updates, namely the [What's New](http://netlogoweb.org/whats-new) page on netlogoweb.org.  We'll also include our version updates for reference on that page.  It's also desirable to have the standard practices recorded for reference. 

## Process for Version Update

Even though Tortoise and Galapagos are primarily only used by the CCL for our projects, having version numbers helps when discussing updates to the software both internally and with external users.

* We will try to follow something resembling a [proper semantic versioning scheme](http://semver.org/) - MAJOR.MINOR.PATCH.  
  * PATCH is for bug fixes and non-disruptive internal infrastructure changes only.  
  * MINOR is incremented for added features but no API changes.  
  * MAJOR is for API changes.
* Galapagos doesn't really define its own public API; it would be odd for another piece of software to depend on it directly.  As such, I suggest locking the MAJOR version of Galapagos to the Tortoise MAJOR version.  
* It is possible to add features to Galapagos without adding to Tortoise, so I suspect the MINOR version will always be equal or greater to Tortoise's MINOR version.  
* And the PATCH version will probably change regularly for both.  

## Process for Release  

* Add any commits to the Galapagos `staging` branch as they are completed.  All tests should pass.
* Release `staging` to `master` on a schedule, probably once per week, marking the release with a matching Tag in Github.
  * Decide on a patch or minor version increase (major should track Tortoise).  
  * The final commit should be to update release notes in Galapagos.  
    * Grab anything relevant from the Galapagos commits, along with the Tortoise and NetLogo commits if there are updates to those upstream packages.  
    * Bug fixes and features should be included in release notes.  Strictly internal issues such as refactoring, dependency updates without new features, and similar can be omitted.
    * Add the version number along with the date for the release, also.  
* If the release included a published Tortoise update, also mark the appropriate commit in Tortoise's `master` branch with a Github release Tag.  
  * Decide on a patch or minor version increase.  

## Emergencies

If an update has to go out immediately, for an urgent bug fix or a feature, it should bypass the `staging` branch and be pushed immediately to `master`, once properly tested on its own.  Release tags should then be added as normal for Galapagos and Tortoise, if appropriate.  The `staging` branch will have to rebase to the new `master` before the normal deploy cycle can continue.  

## Future Items

* It would be somewhat easy to then add an AWS environment to deploy the `staging` code to for some basic smoke testing before release to production.  These tests could possibly be automated with Selenium or another web UI testing suite.  
* Another great addition would be A/B feature testing.  This allows new features to appear for some users for "live" tests, but they can also be easily deactivated by system configuration if things are not working right, or fully activated if things are going well.  
* See what we can do as far as automating the creation of the What's New information.  
  * Ideally we'd be able to pull the commit messages from Github since the prior releases (NetLogo, Tortoise, Galpagos) into a document as a starting point.    
  * Currently the What's New page is HTML, it might be nice to have the updates delivered in an easy to edit format like Markdown.  