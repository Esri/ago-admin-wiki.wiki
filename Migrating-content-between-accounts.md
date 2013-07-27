_Many users will never need to think about using more than one ArcGIS account.  However, there are some situations where you may need to copy maps or other items from one account to another.  This page describes these situations and the workflows that can help you move users' content where it needs to be._

##Between Accounts in the same Organization
This is the easiest situation to handle since there are tools administrators can use at ArcGIS.com to move content items from one account to another or adjust group ownership/membership.  This simply amounts to changing the owner on the existing items/groups.  The help topic on [Managing items](http://resources.arcgis.com/en/help/main/10.1/#/Managing_items/01w100000048000000/) has information needed to assist the admin in this situation.

In this case the items remain within the same organization, which means all references and links between layers, maps, and apps are preserved, and everything continues to work as expected.  Group membership and ownership can also be adjusted using standard tools built into ArcGIS.com.

When migrating many accounts and/or accounts with lots of folders or groups, it can be tedious using the built-in tools.  See the **agoTools python package** on the [[Tools]] page for scripts/code that can help migrate many accounts at once.

##Between Organizations or Public Accounts
Next, we’ll look at situations where you need to move items into or out of an organization or between public accounts.  This includes transferring between:
* accounts in two different organizations
* a public account and an organizational account (or vice versa)
* two different public accounts

One example is someone who has an existing public account that wants to join an organization and bring all their content.  This is an easy situation since all of the content items are brought over in tact.  One wrinkle is that the username of the public account may not comply with organization's standards or policies.  The procedure for the administrator to follow in this situation is [[here|Inviting Public Accounts into Organizations]].

For the other situations where items must be transferred between accounts there are currently (June 2013) no core tools to do this.  Moving items in these situations require 3rd party tools/samples that will likely modify item URLs and unique IDs, and this leads to some additional work to ensure the copied items are wired up correctly.

Items representing services, maps, and apps can be copied between accounts in any of the situations described above using the [ArcGIS Online Assistant](https://github.com/oevans/AGOadmin/wiki/Tools#arcgis-online-assistant) sample app.  This is an unsupported sample app [developed by an Esri employee](http://blogs.esri.com/esri/arcgis/2013/06/05/arcgis-online-admin-tools-on-github/) that will copy certain types of content items between accounts.  But, as mentioned above, there are some additional steps you must go through to ensure your maps and apps continue to work.

_**If you write any tools to help with any of the migration tasks described below, please let us know so we can post them on this wiki!**_

###Layers
Several types of layers must be considered.  Layers that will migrate without any additional help include services from GIS server machines and WMSs (which are simply registered URLs), and feature collections (layers stored as part of the web map).  Services hosted on ArcGIS Online, however, will need to be republished from the source data.
###Maps
Web maps can be copied using the AGO Assistant tool, which will bring over any feature collections stored in the map, GIS server layers, and WMSs, as well as those layers' settings like pop-up configuration, symbols, layer names, visibility range, etc.  Web maps that contain hosted services must be modified to include the new services that you republished (see Layers section above) and you'll also need to reconfigure pop-ups, symbols, etc. on the new layers.  You can copy custom pop-up definitions between layers, but most settings will be reapplied manually.

_**TIP: To quickly create a copy of a single map in a different user account: get the web map ID of the map you want to copy, then open any web map logged into the destination account, replace the webmap ID in the URL with that of the map you want to transfer, then Save As a new map.**_

###Apps
App items can also be copied using AGO Assistant, however, the ID(s) of the underlying web map(s) will be different.  For apps hosted at ArcGIS.com you'll need to get the new web map ID, go to the App item page, click Configure, and replace the old web map ID with the new one.  For apps that you are hosting on your own infrastructure, you'll need to make similar replacements in your app configuration files. 

###File-based content
File sources like shapefiles, KML, and map and layer packages must be uploaded again to your destination account.

##Workflows

**Incorporating an existing public account into an organization account with a new username**

Often you'll have people that have their own public accounts with content that you want to import into 