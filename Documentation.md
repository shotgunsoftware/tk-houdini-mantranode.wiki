The Houdini Alembic Node App provides a custom Shotgun Alembic Output node which makes it easy to standardise the location where alembic files are output.  It can be configured for each environment.

# General Use

In order to use the Shotgun Mantra Node, save your script as a Toolkit work file first and then create a new node via the node menu in Houdini. This will create a node which looks similar to a normal Mantra output node:

<center>
![Mantra Node](images/screenshot_a.png) 
</center>

Rather than entering a path by hand, you just specify which configuration to use and the Toolkit will compute the rest of the path automatically. You can see the computed path in the UI. The location where the renders are written to depends on the Toolkit configuration.

The rendered files will be versioned and the version number will always follow the current Houdini scene file version which will be incremented automatically when you publish using Multi Publish.

## Errors

The Mantra node's Output Picture parameter is a pulldown menu which shows several options including the output path computed by Toolkit. Should there be an error in computing the path, the error will be displayed in the pulldown menu instead of the path as well as the console.