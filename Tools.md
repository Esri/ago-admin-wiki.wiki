_This page has tools (web apps and Python libraries/scripts) to help you administer your ArcGIS Online subscription or Portal for ArcGIS instance._

##Web Apps

**Vector basemap stylers** (**NEW!**):

1. [App](http://esri.github.io/arcgis-vectortile-style-editor) | [code](https://github.com/Esri/arcgis-vectortile-style-editor)
1. http://maps.esri.com/AGSJS_Demos/templates/VectorBasemapStyleEditor/index.html

**[Story Maps: My Stories](http://storymaps.arcgis.com/en/my-stories/)** (added 3 Jun 2015) - _My Stories is an easy way to manage all of your story map applications in one place. It enables you to check and correct many errors such as broken links and sharing inconsistencies between apps, web maps, and layers that prevent your audience from using and enjoying your story maps. ArcGIS Online administrators should make all members who publish story maps aware of this tool._

> NOTE: My Stories is also included in Portal for ArcGIS 10.4.
> To access it go to `https://[domain.com]/[portal-name]/apps/MyStories` (case sensitive).

**[Admin Tools for ArcGIS Online](https://marketplace.arcgis.com/listing.html?id=c34019b0623041608df4d06970a7a96a)** - _**This is a FREEmium tool from Esri Partner GEO-Jobe** that enables administrators to perform common administrative tasks in bulk. See the link to [its ArcGIS Marketplace listing](https://marketplace.arcgis.com/listing.html?id=c34019b0623041608df4d06970a7a96a) for more details on features._

**[Services Status for Organizations](http://maps.esri.com/AGSJS_Demos/OnlineContent/ServiceStatus/index.html)** - _A visual display of the status of services and web maps registered in an organization. Items are organized by user and sharing status._

**[ArcGIS Item Information tool](http://maps.esri.com/AGSJS_Demos/templates/ItemInfo/index.html)** - _Easily explore, search, and filter your items, manage tags, and register services. Source code on Github [here](https://github.com/jgrayson-apl/ItemInfo)._

**[ArcGIS Online Assistant](https://ago-assistant.esri.com)** - _Adds capabilities for working with your ArcGIS Online or Portal for ArcGIS account and content. The source code for this tool is on GitHub; contribute code, log issues or enhancements [here](https://github.com/Esri/ago-assistant)._

* Copy content between accounts in different organizations or Portals
* Inspect (view the JSON) for your content
* Update the URLs of Map Services and other layers in a Web Map
* Update the URL of registered Map Services, Web Mapping Applications, etc
* View user stats

**[AGO Admin Tools](http://pholleran.github.io/agoAdminTools/index.html)** - _For details on each task, log into the tool and select a task.  The source code for this tool is on GitHub [here](https://github.com/pholleran/agoAdminTools)._ **Note that Phil has left Esri so is no longer reachable through the Esri email address shown on the app.**

* Change default map extent
* Change URL key
* Create multi-layer basemap (creation of multi-layer basemaps is supported in arcgis.com as of 3/2016, see [here](http://doc.arcgis.com/en/arcgis-online/create-maps/choose-basemap.htm#ESRI_SECTION1_5C28F0CDBF184E0D96D010E37F799B27))
* Update server/service paths

**[Group Emailer](http://nwdemo3.esri.com/agoladmin/emailgroups.htm)** - _Contact group members and owners by email. The source code for this tool is on GitHub [here](https://github.com/sirws/AGOLGroupEmailAndAdministrationTool). Available actions include:_
* Email members of a selected group
* Email all the users of an ArcGIS organization
* Email all group owners
* Assign all org users to a group

**[ArcGIS Online Catalog](http://bosdemo2.esri.com/Apps/AGOLCat/)** - _Creates a list of all items (or a filtered set of items) from your organization, which is downloadable as a CSV file.  The CSV file can then be easily manipulated as a PivotTable in Excel to provide a report on the number of items, items per user, and much more. For more info or to download the code see this tool's [item description](http://www.arcgis.com/home/item.html?id=e4af83b9bc61420b9827f5291500dd3c) or the source on GitHub [here](https://github.com/sam-berg/AGOLCat)._

**[GroupID Finder](http://developers.arcgis.com/en/javascript/samples/portal_getgroupamd/)** - _Does just what its name implies._

**Federated Search** - _Searches for public items on up to three portals, including ArcGIS.com.  Also includes a handy [guide for advanced searches](https://github.com/ecaldwell/federated-search/blob/master/search-cheat-sheet.md). Code available on GitHub [here](https://github.com/ecaldwell/federated-search)._ (updated 26 Nov 2014)

##Python modules and scripts

_If you haven't used Python on your machine yet, see these instructions on how to [[set up your machine for Python admin scripting]].  See also the [resources for developers](https://github.com/Esri/ago-admin-wiki/wiki/Resources#wiki-for-developers) for tutorials and other Python samples._

**[Append Features with Attachments](https://github.com/bnadler/Append-Features-With-Attachments)** - _A python class to append features to an existing feature class and also append attachments. Designed to be used with feature classes of the same schema. This is especially useful for downloading features from ArcGIS Online feature services (as a FGDB) and appending the features to an existing feature class for edits or archiving._ (added 3 Jun 2015)

**[PortalPy](https://github.com/Esri/portalpy)** - _Python module that allows you to administer Portal for ArcGIS and ArcGIS Online._ (added 22 Apr 2014)

**[ago-tools](https://github.com/Esri/ago-tools)** - _Python package to assist with administering ArcGIS Organizations.  Sample tasks include:_
* Create a spreadsheet of all users
* Update web map layer URLs
* Find new users and add them to a list of groups
* Move all items and transfer ownership and membership of groups between accounts, useful for transitioning to Enterprise logins

**[ArcREST](https://github.com/Esri/ArcREST)** - _A set of python tools to assist working with ArcGIS REST API for ArcGIS Server (AGS) ,ArcGIS Online (AGOL), and ArcGIS WebMap JSON._  (added 15 May 2014) Features include:
* Add, Delete, Update and Query Feature Services
* Upload attachments to feature services
* Publish an MXD to AGOL as a feature service
* Get AGOL,AGS item information

**[Script: Add item](https://github.com/tswanson/AGO_AddItem_Basemap)** - _Adds an item, such as a web map that will be used as a basemap.  This script can be used to add a two-layer basemap item (i.e., basemap + reference layer, like Esri's "Imagery and Labels" basemap) using [this code snippet](https://gist.github.com/oevans/471db96ba59f19252b4a)._

**[Scripts: AGOL Tools by Esri UK](https://github.com/EsriUK/PythonAGOLTools)** - _Scripts include:_
* Overwrite an existing feature service
* Batch publish MXDs to AGO as feature services and web maps

**[agollib by Mark Lindburg @ University of Minnesota](https://github.com/mblindberg/agollib)** - _Monitors an ArcGIS Online subscription and dumps info to a CSV file for analysis (in Excel, for example)._

**[Script: Pull Hosted Features](https://gist.github.com/oevans/6992139)** - _Downloads features (including ATTACHMENTS) from a hosted feature service to a local file geodatabase._ (added 15 Oct 2013, updated 03 Jan 2014)

**[Script: Resize images for thumbnails](https://github.com/tswanson/Photoresize)** - _Resizes a folder of images to the correct size for use as item/group thumbnails._ (added 27 Jan 2014)

##Other Tools
**ArcGIS Online Services Admin** - **NEW!!** (added 14 Sep 2015) - this is newly added to this page, but not a new function of ArcGIS. For any hosted service you have administrator access to you can access additional API functions through an admin page. Visit the service URL and add "/admin/" between "rest" and "services" as shown in this example:

   http://services.arcgis.com/[orgid]/arcgis/rest/admin/services/[service_name]/FeatureServer/0

This services admin page can be used to update aspects of the service definition including changing the schema, adding/changing copyright text, or changing any other aspect of the definition. See [this blog post](http://blogs.esri.com/esri/arcgis/2014/10/19/updating-hosted-feature-services-in-arcgis-online/) and [this doc](http://blogs.esri.com/esri/arcgis/files/2014/10/How-to-Update-Hosted-Feature-Service-Schemas1.pdf) for more information.

**[ArcGIS Online Credit Usage Tracker](http://wdcstudioapps.esri.com/misc/github/AGO%20Credit%20Usage%20Tracker.xlsx)** - _Excel workbook that helps track monthly credit usage for your organization. There are also several charts that help visualize usage by category that help identify anomalies and unusual situations._ (added 8 Feb 2015)

**[Service Publisher for 10.1](http://blogs.esri.com/esri/apl/2012/12/12/arcgis-online-service-publisher-for-10-1/)** - _Desktop add-in that enables batch registration of services from a GIS server to ArcGIS Online.  This version should also work for 10.2.x/10.3.x. There is also a 10.0 version available [here](http://blogs.esri.com/esri/apl/2010/12/11/arcgis-online-service-publisher/)._

**[C# samples for developers](https://github.com/ECain/ArcGISOnlineInteraction)** - _C# samples for developers working with ArcGIS Online/Portal API.  Samples include geocoding, routing, IP address location, feature service creation, aggregation, and more._