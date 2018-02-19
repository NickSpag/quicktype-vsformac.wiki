## Notes on development:

If you're new to VS for Mac extensions, hopefully some of this may help. The extension platform for Visual Studio for Mac uses the MonoDevelop APIs. The API resource is the best place to start:
http://www.monodevelop.com/developers/articles/api-overview/

### Commands:
You create an extension's functionality by registering new commands with an extension point. See the MonoDevelop Extension Tree Reference [here](http://www.monodevelop.com/developers/articles/extension-tree-reference/), for the available areas of the IDE that can be extended.

This extension mainly deals with adding a new command to the Edit Menu. You do two things. Registering the command, and providing a CommandHandler for it. Registering a command, as well as adding a custom line for it to the Edit Menu, are defined in [Manifest.addin.xml](https://github.com/NickSpag/quicktype-vsformac/blob/master/quicktype-vsmac/Properties/Manifest.addin.xml). 

When registering, the id of the command must match a duplicate enum in the same namespace. In our case, a simple `QuickTypeCommands` enum, with a single member of `PasteJSONAsCode` works. The id is then `quicktypevsmac.QuickTypeCommands.PasteJSONAsCode.` The defaultHandler property should refer to the specific handler. Ours is simply PasteJSONAsCodeHandler, so `quicktypevsmac.PasteJSONAsCode.`

To provide a handler, create a subclass of CommandHandler, and override Run() and Update(). Update() is called to determine if the command is enabled. Set the `Enabled` property of the provided `CommandInfo` to true or false, depending on any custom logic. Ours checks if there is a document to paste to, and if there is anything on the clipboard. The run method of course contains the logic of the command itself.

### Adding files:
Set the build action of any bundled resources (in our case a quicktype executable from npm building the core library) as an AddInFile.

### Use of the status bar:
Outlined [here](http://www.monodevelop.com/developers/articles/api-overview/#the-status-bar) for posterity.
