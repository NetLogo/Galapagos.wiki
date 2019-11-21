The goal of the NetTango Builder is to make it easy to create stand-alone HTML pages that combine the NetTango block system and a NetLogo model to allow coding with NetLogo using blocks.

## Usage

The intended workflow is:

- Choose a model from the library or import a created model from your computer and update it for a block-based interaction.
- Create one or more block workspaces that hold model-specific block definitions.
- Create appropriate block definitions inside each block workspace to allow interaction with the model.
  - A critical part here is defining **procedure blocks**.  These will be the bridges between the NetLogo model and the NetTango blocks.
- Update the model code to use the procedures defined in the workspaces.
- Test and tweak until it's ready.
- Export the finished HTML page, post it somewhere, and use!  Or, export the finished NetTango JSON file, post it somewhere, and hot-link to it!

For a detailed breakdown of the process, check out the [[NetTango Builder tutorial]].

### Buttons

- **Add New Block Space** - adds a new, separate block workspace.  Multiple block workspaces can be used to separate logical content - Sheep from Wolves, Setup from Actions, whatever is appropriate to the model.
- **Refresh Model Styles** - re-applies any extra CSS changes from the **Extra CSS to include** text area to the model.
- **Save NetTango Progress** - saves the NetLogo model, NetTango block spaces, and visual tweaks into your browser's local storage.  If you close and re-open the builder page you can pick up where you left off.
- **Export NetTango Page** - creates a standalone HTML page that contains the NetLogo model, the NetTango spaces, and the visual tweaks ready to use.  Also saves your work to local storage.
- **Clear Model and Spaces** - everything will be gone, and you'll have a blank slate to start from.  Note, if you hit this on accident (even though it confirms), you can reload the page and you'll be back at the last point before you saved or exported.
- **Export NetTango JSON** - exports the NetLogo model and NetTango workspaces into a text file so you can do whatever you'd like with it - keep it in a better storage area, share it with someone else, use it on a different computer.  You can also post it online and hot-link to it for use without exporting the static HTML file.  Also saves your work to local storage.
- **Import NetTango JSON** - imports a file created with the **Export NetTango JSON** button.

### Pre-Defined Block Definitions

There is an **Add Block** button that will let you add a NetTango block definition to a workspace (hit **Add New Block Space** to get a workspace if you don't have any).  Because block definitions are a little complicated, we've included a bunch of pre-sets that should make things easier.  The "Basics" are the least-specific, so will require the most input to be usable.  The others should be more specific and ready-to-go with minimal edits, but they're also good starting points if you have a similar code block in mind.

### Visual Changes (CSS)

There are a bunch of pre-built visual tweaks you can apply.  They are hopefully self-explanatory by name, and checking the box means they'll be applied to the exported HTML file.  In the NetTango Builder, some of these do not hide elements as they would in the NetTango Player - since you may want to edit code in the code tab or unlock authoring mode while setting up your model.  Instead they provide a visual cue that they will be invisible in the result by getting "grayer" while you're building.

You can also write any CSS you'd like included in the exported HTML in the **Extra CSS to include** text area.  This requires knowing how to find the right HTML classes to use using the web developer console, but it's not too hard.

### Manual Changes to NetTango Spaces

If there is some feature not yet available or a change that's not possible in the NetTango Builder, you may be able to handle it by directly editing the NetTango block workspace JSON.  Each block workspace contains the exact **Block Definition JSON** that is used by NetTango; it's updated as you work.  For a manual edit, I recommend copying the JSON into a nice text editor, modifying it there, and then pasting the results back in.  Then hit the **Apply JSON to Space** button and you should see the updates applied.

### Wolf-Sheep Testing Defaults

Hit the **Load WSP Testing Defaults** button at the bottom to load up a pre-made version of Wolf-Sheep Predation for NetTango.  It includes some example blocks to give you an idea of how things work.  Make sure to check how the procedures are defined and used in the code tab of the model.

## Sharing NetTango Builder Models

The simplest way to share a NetTango Builder model is to use the **Export NetTango Page** button to save a standalone HTML file with the model and all needed code to run.  You can post that HTML file on a web site and include it in other web pages.  The upsides to using this method are that it's very simple and the model will always continue work as-is (barring any web browser changes).  The downside to this method is that the exported pages are typically very large, since they include all the code for NetLogo Web and NetTango.  If you're going to be presenting many NetTango models, this can be slow even with fast internet connections.

### Hot-Linking Models

The other way to share a NetTango Builder model is by hot-linking to the NetTango JSON file that you exported with the **Export NetTango JSON** button.  You can then post this file on a website, and link the NetLogo Web site to it in order to run it.  The NetTango model files are relatively small, and the NetLogo Web and NetTango code is typically cached by web browsers, which greatly reduces time to get things compiled and running.

- To share for editing, use `https://netlogoweb.org/ntango-build?netTangoModel=$LINK_TO_YOUR_MODEL`
- To share in play mode without editing features, use `https://netlogoweb.org/ntango-play-standalone?netTangoModel=$LINK_TO_YOUR_MODEL`.

Here is an example linking to the final model from the tutorial:

- For editing: http://netlogoweb.org/ntango-build?netTangoModel=https://raw.githubusercontent.com/wiki/NetLogo/Galapagos/resources/Slime-tutorial_final.ntjson
- For playing: http://netlogoweb.org/ntango-play-standalone?netTangoModel=https://raw.githubusercontent.com/wiki/NetLogo/Galapagos/resources/Slime-tutorial_final.ntjson

Whatever site you host your NetTango model at must allow [cross-origin resource sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).  More tips for setting this up for your model host are in the [the docs for sharing models on NetLogo Web](http://netlogoweb.org/docs/faq#hosting-nlw-files).

## Needed Features / Improvements

The NetTango Builder is not yet a production-quality application, and numerous improvements are already envisioned.  This list is not comprehensive and there are many more suggestions we're tracking, but it is presented to give an idea of the larger items the team is already thinking about.

- A better to way to handle lots of blocks in a workspace, along with very long chains of blocks in a program.
- Auto-save of work in progress, instead of saving during export.
- Undo/redo of changes.
- More interactivity for editing blocks such as right clicking to edit and dragging them to different locations in the block menu.
- Better handling of fonts and colors for blocks, probably specified workspace or model-wide instead of per-block.
- Move the checkbox options into a dialog instead of putting them in the main editing area.
- Setup a proper menu system instead of the row of buttons, including better confirmation dialogs.
- Add code highlighting in the block edit form's code format boxes, the NetLogo Code output box, and maybe the NetTango workspace JSON area.
- Some direct support for creating and updating variables with blocks, both global and local.
- Better support for the expression editor, allow it to do more interest things including interacting with variables.
- Provide some way to restrict where blocks can be placed in a program, either for NetLogo syntactical correctness or for modeling purposes.
- Add a way to include sounds for block actions.
- Create some sort of library for NetTango Builder models.
- Some way to see what the generated code is for each block in a program, by clicking something on the block itself and by identifying each portion of the generated code with the source block.
