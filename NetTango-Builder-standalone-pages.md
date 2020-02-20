Often, the end product of creating a project with the [[NetTango Builder]] is an exported standalone HTML page.  This page contains all of the code to run a NetTango/NetLogo model, and can be uploaded on its own to a web site, or included in another page as [an `iframe` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe).

## Browser Local Storage Auto Save

Often you want to save progress of a NetTango model, so that users can reload the page, or came back later and continue from where they left off.  At the moment, this is directly supported in NetTango/NetLogo projects using browser local storage.

If you have an exported NetTango standalone page called `Wolves-and-sheep.html`, you can embed it in an `iframe` and enable "auto save" of block changes to browser local storage like this:

```html
<html>
  <head>
    <title>Wolves and Sheep Wrapper</title>
  </head>
  <body>
    <script type="text/javascript">
      function setupSpaceSaving() {
        var netTango = window.frames[0].netTango;
        netTango.setSpaceChangeListener( () => { netTango.storePlayProgress(); } );
      }
    </script>
    <iframe src="Wolves-and-sheep.html" style="width: 100%; height: 1500px; margin: auto;" onload="setupSpaceSaving();" />
  </body>
</html>
```

Then when you reload the page, the NetTango model should reload will all changes the user made.  Note if you have multiple `iframe` elements in a page, you may have to alter the `window.frames[0]` expression to get the right one.

You can pass any function you like to the `netTango.setSpaceChangeListener()` method, and it will be called each time the blocks are changed by the user.  The `netTango.storePlayProgress()` call then takes the current blocks made by the user and inserts them into browser local storage.

Each exported NetTango standalone page gets a unique `storageId` string value included with the data in its `ntango-code` section.  This value lets different exported pages use different local storage space, in case you have multiple pages on the same domain (the usual way local storage is divided up).

If you want to reset the local storage so the user is left with the original code the page was exported with, you can run this in the web developer console, or you can attach the `resetNetTango` function to a reset button for the user to click:

```javascript
function resetNetTango() {
  var netTango = window.frames[0].netTango;
  netTango.storage.set('playProgress', { });
  // need to immediately reload with the exported data in the page
  // otherwise more changes could get saved back to local storage
  netTangoCodeElement = window.frames[0].document.getElementById('ntango-code');
  var data = JSON.parse(netTangoCodeElement.textContent);
  netTango.builder.load(data);
}
// to use the function
resetNetTango();
```
