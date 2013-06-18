#Moving Content Between ArcGIS Accounts
Many users will never need to think about using more than one ArcGIS account.  However, there are some situations where you may need to copy maps or other items from one account to another.  This post describes these situations and the workflows that can help you move your content where it needs to be.

##Between User Accounts in the same Organization
This is the easiest situation to handle since there are tools your organization’s administrators can use at ArcGIS.com to move content items from one account to another.  This simply boils down to changing the owner on the existing items.  The help topic on Managing items has the information needed to help the admin in this situation.

In this case the items remain within the same organization, which means all references and links between layers, maps, and apps are preserved.  Nothing else needs to be done, and everything continues to work as expected. 

##Across Organizations or Public Accounts
Next, we’ll look at situations where you need to move items into or out of an organization or between public accounts.  This includes transferring between:
* accounts in two different organizations
* a public account and an organizational account (or vice versa)
* two different public accounts

Moving items in this manner will modify their URLs and unique IDs, which requires a bit of additional work to ensure the items are wired up correctly.

##Tools and Methods
Items representing services, maps, and apps can be copied between accounts in any of the situations described above using the [ArcGIS Online Assistant]( https://s3.amazonaws.com/dtc-apps/AgolAssistant/index.html) sample app.  This is an unsupported sample app [developed by an Esri employee]( http://blogs.esri.com/esri/arcgis/2013/06/05/arcgis-online-admin-tools-on-github/) that will copy content between accounts.  But, as mentioned above, there are some additional steps you must go through to ensure your maps and apps continue to work.
###File-based content
File sources like shapefiles, KML, and map and layer packages must be uploaded again to your destination account.
###Layers
There are a few types of layers that must be considered.  Layers that will migrate without any additional help include services on GIS server machines (these are simply registered URLs), WMSs, and feature collections (layers stored as part of the web map).  Services hosted on ArcGIS Online, however, will need to be republished from your source data.
###Maps
Maps copied
hosted services will need to be re-added/configured
feature collections ok
###Apps
Remap new web map IDs in your configuration file (for apps hosted on your infrastructure) or configuration settings (for apps hosted on ArcGIS.com).
