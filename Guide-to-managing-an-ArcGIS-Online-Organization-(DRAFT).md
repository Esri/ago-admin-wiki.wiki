_Note: Moving sections below to [[Best Practices]] pages when complete._

1. Governance (_Admin roles moved to [[Best Practices]]_)
1. Initial Configuration (_moved to [[Best Practices]]_)
1. Curation
1. Maintenance
1. Reporting

## Curation

_Promoting your organization's best examples of maps and apps is a good way to improve visibility of your mapping platform and also educates other members on best practices and quality standards._

The Administrator, or preferably the designated content curator(s), should periodically search the new items in the organization to find and promote the best maps and apps.  There are several places where these items can be posted to get good visibility.

* Feature items ribbon on the organization's home page (see [Configure the home page](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Configure_home_page/010q000000mr000000/))
* The organization's gallery (see [Configure the gallery](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Configure_gallery/010q000000mp000000/))
* Other stand-alone gallery apps (see [Create apps from groups](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Create_apps_from_groups/010q000000n1000000/))
* Galleries embedded in websites (see [Embed maps and groups](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Embed_maps_and_groups/010q00000095000000/))

To find new content simply run a search for content in your org using your orgID and sort it with the latest items at the top of the search results.  You can start by using the link to "Find...Last items added to the organization" on the right side of the **My Organization** page.  When you find interesting content you can share it right to your feature items or gallery groups.  You'll want to make sure the item has the right permissions (visible by Everyone or your Organization).

This is often a good time to remind/teach members about good documentation practices.  If the item description is filled out well and has a good thumbnail image and descriptive tags, then the item is ready to share.  If it is lacking some of these components the you (or the content curator) should contact the item owner and indicate that they did a great job on the map and you want to feature it; however, you'd like them to please improve the item description before promoting it.  Give them some direction about what you'd like them to do.

## Maintenance Tasks

_The main components of an ArcGIS Organization are **users, items, and groups**.  For each of these components there are maintenance tasks that must be performed to keep an organization uncluttered and optimally useful for the members.  These maintenance tasks also improve the security of your organization and help you get the most value for your service credits._

_The list below also indicates what python scripts/samples are available to help with these tasks in our [ago-tools python library on GitHub](https://github.com/Esri/ago-tools). If you haven't used these tools before, [[Set up your machine for python admin scripting]] first._

* [[Maintenance Tasks: Users]]
* [[Maintenance Tasks: Items]]
* [[Maintenance Tasks: Groups]]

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