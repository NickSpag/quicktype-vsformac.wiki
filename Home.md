## Notes on development:

The extension platform for Visual Studio for Mac uses the MonoDevelop APIs. The API resource is the best place to start:
http://www.monodevelop.com/developers/articles/api-overview/

### Commands:
You create an extension's functionality by registering new commands with an extension point. See the MonoDevelop Extension Tree Reference [here](http://www.monodevelop.com/developers/articles/extension-tree-reference/), for the available areas of the IDE that can be extended.

This extension mainly deals with adding a new command to the Edit Menu. It's defined in [Manifest.addin.xml](https://github.com/NickSpag/quicktype-vsformac/blob/master/quicktype-vsmac/Properties/Manifest.addin.xml) 



Uses the status bar:
http://www.monodevelop.com/developers/articles/api-overview/#the-status-bar
