## Notes on development:

The extension platform for Visual Studio for Mac uses the MonoDevelop APIs. The API resource is the best place to start:
http://www.monodevelop.com/developers/articles/api-overview/

### Commands:
You create an extension's functionality by registering new commands with an extension point. See the MonoDevelop Extension Tree Reference [here](http://www.monodevelop.com/developers/articles/extension-tree-reference/), for the available areas of the IDE that can be extended.

This extension mainly deals with adding a new command to the Edit Menu. Both adding a line/button to the Edit Menu, as well as registering the command itself, are defined in [Manifest.addin.xml](https://github.com/NickSpag/quicktype-vsformac/blob/master/quicktype-vsmac/Properties/Manifest.addin.xml). You register the actual command in the XML like so:
`<Extension path="/MonoDevelop/Ide/Commands/Edit">`
`<Command id="quicktypevsmac.QuickTypeCommands.PasteJSONAsCode" _label="Paste JSON as Code" disabledvisible="true" defaultHandler="quicktypevsmac.PasteJSONAsCodeHandler" />`
`</Extension>`



Uses the status bar:
http://www.monodevelop.com/developers/articles/api-overview/#the-status-bar
