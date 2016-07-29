# English Documentation

*Introduction*

Historically, interfacing with GLPI OCS Inventory NG server was achieved via the  directly integrated "OCSNG  mode" into GLPI. 
This "OCSNG mode" has offer to our users a quick and easy interface for many years.

Nevertheless this mode had a major drawback, it required perfect timing versions of GLPI with the OCS Inventory NG versions and makes difficult to maintain the whole.

To solv ethis problem, it was decided to develop a GLPI plugin for  OCS Inventory NG and remove the "OCSNG mode" in the GLPI's version 0.84.

This plugin will allow better scalability interfacing GLPI / OCS Inventory NG.

Of course, we took care to ensure a seamless migration for users of versions prior to 0.84. 
These users have just to install GLPI version 0.84 and install the new GLPI plugin OCS Inventory NG. The plugin automatically retrieves datas and settings from the old "OCSNG mode".



# Installation

## [[New installation]]

## [[Migration from GLPI 0.83 to 0.84| Migration GLPI <0.84 "Mode OCS" TO GLPI 0.84 + plugin OCSINVENTORY NG]]