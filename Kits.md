Kits
=====

Recent Changes mean that kits not longer need to be written up in the kits.yml file prior to 
loading the plugin 
They can be dynamically created and saved in game via 

`/sg createkit <kitname>`

The initial economy value is set as 0 and the icon is set as whatever is in the mainhand.  This can be
edited  and then the server restarted via `kits.yml`.

The system has changed the way the itemstacks are read in and out of `Kits.yml` so you cant use the 
previous method of writing itemstacks - its now using full serialization so this is the default way to
create kits. It will still load the old style and convert them when you add the first new kit.
