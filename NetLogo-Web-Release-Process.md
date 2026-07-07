The goal of the **NetLogo Web** release process is to give a single source of truth for end-user information on release updates, namely the [What's New page on netlogoweb.org](http://netlogoweb.org/whats-new).  We'll also include our version updates for reference on that page.  It's also desirable to have the standard practices recorded for reference.

## Process for Version Update

Even though **Tortoise** and **Galapagos** are primarily only used by the CCL for our projects, having version numbers helps when discussing updates to the software both internally and with external users.

* We will try to follow something resembling a [proper semantic versioning scheme](http://semver.org/) - MAJOR.MINOR.PATCH.
  * PATCH is for bug fixes and non-disruptive internal infrastructure changes only.
  * MINOR is incremented for added features but no API changes.
  * MAJOR is for API changes.
* **Galapagos** doesn't really define its own public API; it would be odd for another piece of software to depend on it directly.  As such, we will lock the MAJOR version of **Galapagos** to the **Tortoise** MAJOR version.
* It is possible to add features to **Galapagos** without adding to **Tortoise**, so the the MINOR version of **Galapagos** will always outpace **Tortoise**'s MINOR version.
* And the PATCH version will probably change regularly for both.

## Workflow

* Add any commits to the **Galapagos** `main` branch as they are completed.  All tests should pass.
  * It is permissible to force-push fixes to `main` to fix omissions or small bugs in order to preserve a linear commit history, but hopefully this will be a rare occurrence.
  * Verify that the changes don't have any undesirable side-effects and perform any other smoke testing needed at [https://staging.netlogoweb.org](https://staging.netlogoweb.org).
* Release `main` to `production` on a schedule, hopefully every two weeks, marking the release with a matching tag in Github.

## Process for Release

* Update the models library in Tortoise and Galapagos if there are any changes to bring in.
* Decide on release versions for Tortoise and Galapagos.
* If there are Tortoise changes for the release not yet published and used in Galapagos, publish them from Tortoise and update the version in Galapagos' `build.sbt`.
* Update the  `NETLOGO_VERSION` in `session-lite.coffee`.
* Update the release notes in `whatsNew.scala.html`.
  * Grab anything relevant from the **Galapagos** commits, along with the Tortoise and NetLogo commits if there are updates to those upstream packages.
  * Bug fixes and features should be included in release notes.  Strictly internal issues such as refactoring, dependency updates without new features, and similar can be omitted.
  * Add the version number along with the date for the release, also.
* Do a quick check of the release notes and version changes locally.  Make a commit with these changes.
* Extract a standlone bundle from `localhost:9000/standalone?empty` (Export: HTML) to save as `public/versions/#.#.#.html` with the new version number as the name.
  - **Note:**  THis must be done after the version change commit is complete and finalized.  You must extract the bundle with a clean repository (no uncomitted changes) or the bundle will contain a `-dirty` commit hash for the `netlogo-version`.  If you need to force a change to the version commit, you must also regenerate a clean HTML file.  Yes this is finicky and should be automated.
* Merge and push to `main` and run some smoke tests in staging once deployed.
* Merge and push to `production` and run smoke tests in production once deployed.
* Mark the release commit with a proper release tag.
* **Tortoise**: If the release included a published Tortoise update, also mark the appropriate commit in Tortoise's `main` branch with a release tag.

## Automated Helpers (Optional)

Three optional `sbt` tasks automate the local, repetitive parts of the steps above.  They are just a convenience, **the manual process is perfectly fine**, and you can mix and match (e.g. run `startRelease` but do everything else by hand).  Nothing here pushes anything; deploying to `main`/`production` is a deliberately manual step.  They assume a sibling **Tortoise** checkout (configurable via `tortoiseDirectory` in `build.sbt`).

They bracket the two spots where you need to do something by hand: editing the release notes, and generating the standalone bundle.  The commands will output the necessary manual steps as well.

* `sbt "startRelease #.#.#"` — creates the `#.#.#-release` branch (if needed), syncs the models library from Tortoise, bumps `NETLOGO_VERSION`, and drafts a `whatsNew.scala.html` section from the Galapagos and Tortoise commit messages since the last tag (merges contribute only their own subject line).
  * Run with no version (`sbt startRelease`) to print the current version.
  * **Then, by hand:** review/trim the drafted notes (they are marked `DRAFT`; internal-only items should be removed) and eyeball the models-library diff.
* `sbt "finalizeRelease #.#.#"` — commits the version, notes, and models changes.  This leaves a clean repo, which is required before the next step.
  * **Then, by hand:** extract the standalone bundle from `localhost:9000/standalone?empty` (Export: HTML) and save it as `public/versions/#.#.#.html`.
* `sbt "tagRelease #.#.#"` — commits the bundle and creates the `v#.#.#` tag (it refuses a bundle that carries a `-dirty` stamp).  Push and deploy manually as usual afterward.

## Smoke Testing

Here is a short list of things to smoke test when performing a release to staging or to production.  This list isn't exhaustive, but it should give a good idea that nothing major is broken.  If releases affect or don't affect particular functionality then more or less testing should be done.

- Navigation (between models) - On the launch page, confirm you can search for other models, that you can select a different model and have it load, and that you can click "back" in the browser to go to the previous model.
- Model simulation - A good model to check is Wolf Sheep Predation.
  - Run a model, make sure the basics work.
  - Check that plots are working.
  - Check that authoring works - try moving a widget and editing its properties.
  - Enter a command or two in the Command Center.
  - Edit some code in the NetLogo Code tab, recompile, and confirm the model still runs.
  - Run exports to an `nlogo` file and an `html` file.
- NetTango Builder
  - Load the WSP testing defaults
  - Play with some blocks, confirm they generate code
  - Recompile the NetLogo model to confirm block code are coming in.
  - Test an export of the model HTML, open it to confirm it worked.
- Documentation - Check the `What's New` page, check one or two of the `Documentation` pages.

## Emergencies

If an update has to go out immediately, for an urgent bug fix or a feature, it should bypass the `main` branch and be pushed immediately to `production`, once properly tested on its own.  Release tags should then be added as normal for **Galapagos** and **Tortoise**, if appropriate.  The `main` branch will have to rebase to the new `production` before the normal deploy cycle can continue.

## Future Items

* Another great addition would be A/B feature testing.  This allows new features to appear for some users for "live" tests, but they can also be easily deactivated by system configuration if things are not working right, or fully activated if things are going well.
* The What's New draft is now generated by the `startRelease` helper (see [Automated Helpers](#automated-helpers-optional)), which pulls **Galapagos** and **Tortoise** commit messages since the last tag.  Pulling **NetLogo** commits is still a manual step.
  * Currently the What's New page is plain HTML, it might be nice to have the updates delivered in an easy to edit format like Markdown that is auto-converted.
