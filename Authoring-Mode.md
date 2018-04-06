Like desktop NetLogo, NetLogo Web now also has support for authoring models (e.g. change "Code" content and creating/editing/moving/resizing/deleting widgets).  Unlike in desktop NetLogo, though, NetLogo Web models operate in one of two different modes at any given time: Interactive mode or Authoring mode.  To toggle between the two modes, click the gray lock icon in the top-left corner of model area (right below the "powered by NetLogo" link).  While in Interactive mode, the model is usable like normal, and that widgets cannot be added, removed, resized, repositioned, or edited.  While in Authoring mode, the Command Center and widgets are disabled, and the model cannot run or be interacted with, while widgets *can* be added, removed, resized, repositioned, and edited.  The model's "Info" content can only be modified in Authoring mode.  The model's "Code" content can be modified in either mode.

Since the subject of this tutorial is "how to use Authoring mode", the rest of this document will assume that your model is currently in Authoring mode.

### Editing

Existing widgets can have their properties edited by double-clicking them or right-clicking them and selecting "Edit".  This is true of the model's title, as well.  If you press the `Escape` key, click the 'X' in the corner of the dialog window, or click "Cancel", all changes to the configuration dialog will be discarded, and the dialog will close.  Otherwise, upon clicking "OK", all changes to the configuration dialog will be accepted and applied to the corresponding widget.

### Creation

In order to create new widgets, right-click the white-colored background of the widget area.  This will give you a menu of creatable widgets to choose from.  When you click one of the options in that menu, a dialog will appear for configuring the new widget that you are creating.  If you press the `Escape` key, click the 'X' in the corner of the dialog window, or click "Cancel", creation of the widget will be aborted, and the dialog will close.  Otherwise, clicking "OK" will finalize the creation of the widget.

Note: Plot widgets cannot currently be created or edited in NetLogo Web (though we plan to add that functionality soon).

Note: A single model cannot have more than one View widget or Output widget.

### Selection, Sizing, and Movement

If you single-click on a widget, it will be selected.  You can move a widget to a different location in the widget area by clicking and dragging it to the new location.  You can even move it to an edge of the widget area in order to trigger an automatic expansion of the widget area.

On the topic of resizing, widgets can be resized by grabbing and dragging the gray boxes that appear on its edges when it is selected.  Widgets automatically "snap to grid" when moved or resized, but, if you're editing a model from the desktop application version of NetLogo, you might find that the widgets are not necessarily snapping to the same grid between the two platforms.  To help with this, the `Control` (or `Ctrl`) key can be held down to avoid snapping to the grid while moving or resizing a widget, and the arrow keys can be used to move the selected widget one pixel in the arrow key's direction.

Note: If you would like to hide the gray boxes around selected widgets (which can be useful to do temporarily, when trying to line up widgets), the boxes can be toggled with the `Control+Shift+h` key combination (or `Command+Shift+h` on Mac OS).

Note: NetLogo Web does not yet support multi-widget selections.

### Deletion

With the exception of the View widget, all widgets can also be deleted.  In order to delete a widget, select it and press the `Delete` key on your keyboard (unless you're on a Mac, in which case, your `Delete` is treated like `Backspace` is on non-Mac computers, and won't delete the widget, and might lead to your browser going to the previous page), or right-click the widget and select "Delete".

Note: Deleting a widget can cause the model to start generating compilation errors (e.g. if you delete a Slider widget that declares a variable that is referenced in the "Code" section).  Of course, this can be remedied by adding a new widget that declares that global variable, or by editing the "Code" tab or broken widgets to remove references to the now-removed variable.

### Problems?

Please report bugs to bugs@ccl.northwestern.edu and send any feedback you might have to feedback@ccl.northwestern.edu