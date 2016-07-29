# Migration GLPI <0.84 "Mode OCS" TO  GLPI 0.84 + plugin OCSINVENTORY NG


## I already used OCS server with GLPI 0.83 and older

After decompression of archive file in the plugins directory of glpi, be connected on GLPI as administrator :

Menu : Setup / Plugins / OCS Inventory NG / Installation

This action install the plugin.

Don't forget to activate the plugin



## I used GLPI "OCS MOD" to synchronize GLPI with an OCS server.

All your parameters will be save and keep by the plugin. 

You can check :
- rights in tab "Link OCSNG" of the profile
- if automatic task "ocsng" is activate


## I used synchronization of massocsimport plugin

The massocsimport import is now in the plugin ocsinventory NG.

So, don't uninstall plugin massocsimport as long as the plugin ocsinventory ng is not operational (you will loose your old configuration)

- Change the plugin configuration : synchronization method to Expert

You can also check rights in tab "Link OCSNG" of the profile

In plugin menu, you will find old menus of massocsimport on the right place.


### Import en masse

[[en_massimport_manual|User manual]]