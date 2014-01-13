_Note: Moving sections below to [[Best Practices]] pages when complete._

1. Governance (_Admin roles moved to [[Best Practices]]_)
1. Initial Configuration (_moved to [[Best Practices]]_)
1. Maintenance
1. Reporting

## Maintenance Tasks

_The main components of an ArcGIS Organization are **users, items, and groups**.  For each of these components there are maintenance tasks that must be performed to keep an organization uncluttered and optimally useful for the members.  These maintenance tasks also improve the security of your organization and help you get the most value for your service credits._

_The list below also indicates what python scripts/samples are available to help with these tasks in our [ago-tools python library on GitHub](https://github.com/Esri/ago-tools). If you haven't used these tools before, [[Set up your machine for python admin scripting]] first._

* [[Maintenance Tasks: Users]]
* Maintenance Tasks: Items

### Items
  1. find/remove old/unused items (periodic reminders to users)
    * SCRIPT - Search All User Items (change to filter by date)
  1. transfer items from retired accounts
    * SCRIPT - Migrate Account sample
  1. transfer items when migrating to enterprise logins
    * SCRIPT - Migrate Account sample
  1. update service URLs when servers change
    * SCRIPT - Update Registered URL For Service Or App sample

### Groups
  1. curate featured content/gallery groups (assign to other staff, if possible)
  1. maintain organization's basemap group
    * Use new option to automatically include Esri basemaps (must be re-checked and saved after each site update).  See [help](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Configure_map_viewer/010q000000mm000000/) for details.
  1. maintain current app templates in organization's app group across releases
  1. maintain "featured groups" list

## Monitoring & Reporting

  * System Usage
    * Basic statistics
      * Number of Users - Total, New
      * Number of Groups - Total, New
      * Number of Items - Total, New
      * Top 10 most active users
      * Top 10 most viewed items
      * Users/groups with the most items
    * SCRIPT - Create User List CSV (include and/or filter by last login date or disabled status)
    * SCRIPT - Search All User Items (change to filter by date)
  * Credit Usage
    * _Excessive or wasteful use of credits will be defined differently for each organization.  Even heavy use of a cloud service often offers the best value. Rather than simply targeting all instances of heavy credit use as excessive, look to identify usage that is not mission critical, duplicates effort or is redundant, or uses services/data that are also available locally._
    * monitor credit usage weekly/monthly
    * determine when additional credits are needed
    * identify/investigate excessive or wasteful use of credits (and evaluate/suggest possible alternate solutions for unjustified usage).
      * tiled services cached to large scales (cache only scales needed, build large tile packages in Desktop)
      * large feature services (simplify geometries, publish to Server if available)
      * duplicate layers (search for layers before publishing)
      * large/repeated geocoding jobs from same user(s) (encourage use of Desktop/Server locators, discourage re-geocoding of same data, publish commonly used layers to system and publicize them)
      * large/repeated geo-enrichment jobs from same user(s) (purchase local data, Community Analyst subscription, request analysis by GIS professional)
  * Subscription value
    * _Capture information about how the subscription is being used and periodically provide it to members and other stakeholders to communicate its value._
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