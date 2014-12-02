_Note: Content below is in DRAFT form and may be incomplete, untested, or unedited. Finished content will be moved to [[Best Practices]] pages as it is completed._

1. Governance (_Admin roles moved to [[Best Practices]]_)
1. Initial Configuration (_moved to [[Best Practices]]_)
1. Curation (_moved to [[Best Practices]]_)
1. Maintenance
1. Reporting

## Governance
### Publishing Workflows for Portal

_There are many paths to publishing your data as web services when using Portal with a hosted GIS server site, and each has benefits and limitations.  Below is a summary of these options and some of the main considerations for each._

#### From Desktop to Portal
* Service Type(s): feature and tile
* No OGC support at time of publishing (admin can later enable KML, WMS, etc. on the published service)

#### From Desktop to Server
* Service Type(s): map, feature, tile (via cached map)
* Optional OGC support available at time of publishing
* For large tile services, create a tile package on Desktop and upload to/publish from Portal to avoid using server resources for caching, if constrained.

#### From Portal (to Portal only)
* Service type(s): map notes, web map layer, features
* Publish feature service if the layer should be searchable and useable by others
* Use a web map layer when adding smaller CSV or shapefile sources that don't need to be reused in other maps.
* Use Map notes if you are sketching new information that will be used with the current map only

#### From Esri Maps for... to Portal
* Service type(s): features
* For people comfortable with Excel

## Maintenance Tasks

_The main components of an ArcGIS Organization are **users, items, and groups**.  For each of these components there are maintenance tasks that must be performed to keep an organization uncluttered and optimally useful for the members.  These maintenance tasks also improve the security of your organization and help you get the most value for your service credits._

_The list below also indicates what python scripts/samples are available to help with these tasks in our [ago-tools python library on GitHub](https://github.com/Esri/ago-tools). If you haven't used these tools before, [[Set up your machine for python admin scripting]] first._

* Maintenance Tasks: Users - completed see [Best Practices](https://github.com/Esri/ago-admin-wiki/wiki/Best-practices#maintenance)
* Maintenance Tasks: Items - completed see [Best Practices](https://github.com/Esri/ago-admin-wiki/wiki/Best-practices#maintenance)
* [[Maintenance Tasks: Groups]] -  in progress

Here's some info on [[Migrating to enterprise logins (DRAFT)]]

## Monitoring & Reporting

### System Usage
Some of the basic statistics that are useful for administrators to monitor include:
* Number of Users - Total, New
* Number of Groups - Total, New
* Number of Items - Total, New
* Top 10 most active users
* Top 10 most viewed items
* Users/groups with the most items.

There are several tools available to help administrators obtain information about usage.
  * WEB APP: [Activity Dashboard for ArcGIS](http://activitydashboard.arcgis.com) - this free tool can be found in the ArcGIS Marketplace and enables you to quickly view activity-based metrics, real-time use reports and other useful information about your online mapping platform.
  * SCRIPT: [Create User List CSV](https://github.com/Esri/ago-tools/blob/master/samples/createUserListCSV.py) (include and/or filter by last login date or disabled status)
  * SCRIPT: [Search All User Items](https://github.com/Esri/ago-tools/blob/master/samples/searchAllUserItems.py) (change to filter by date)

### Credit Usage
_Excessive or wasteful use of credits will be defined differently for each organization.  Even heavy use of a cloud service often offers the best value. Rather than simply targeting all instances of heavy credit use as excessive, look to identify usage that is not mission critical, duplicates effort or is redundant, or uses services/data that are also available locally._
* monitor credit usage weekly/monthly
* determine when additional credits are needed

_Identify and investigate excessive or wasteful use of credits (and evaluate/suggest possible alternate solutions for unjustified usage). Activities to address through user education are listed below along with possible solutions._
  * Tiled services cached to large scales -- try caching only the scales needed or building the tile cache in Desktop (as a tile package) rather than Online.
  * Large feature services -- try simplifying geometries or publish to an on-premises GIS server, if available
  * Duplicate layers -- try: searching for layers to see if they are already available before publishing
  * Large/repeated geocoding jobs from same user(s) -- try encouraging the use of Desktop/Server locators, discouraging re-geocoding of same data, and/or publishing commonly used layers to system and publicizing them
  * Large/repeated geo-enrichment jobs from same user(s) -- try purchasing local data, Community Analyst subscription, or request analysis by an on-staff GIS professional

### Subscription value
_Capture information about how the subscription is being used and periodically provide it to members and other stakeholders to communicate its value._
* How much money is your subscription saving you (ROI) in...hardware? software? data licensing? time?
* How much faster/more nimble are your organization's mapping capabilities?
* How many more staff are able to make/share maps?
* What maps/apps have been...
  * embedded in website? published? tweeted?
  * used in periodic meetings?
  * used to make critical decisions?
  * noticed/compliments by executives, partners, the public

=========================

Inspiration/Task...It would be great to complement these [python scripts] with a brief guide to managing an ArcGIS Online implementation. In that story you could illustrate how to really leverage these tools. Is this something you could put together and share? Maybe others that follow your posts could also help...