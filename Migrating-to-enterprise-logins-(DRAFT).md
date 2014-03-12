### Things to know before migration

* **Esri Maps for Office** - Any layers/maps you have shared from Excel can no longer be able to be updated once they have been migrated to your new enterprise login account. The layers will continue to exist in their current form, but if they need to be updated they must be republished (and then any related maps/apps must be updated with the new layers).
* **Desktop** - Testing indicates that hosted layers shared from Desktop can be accessed and updated ("overwritten") from your new enterprise login account.
* **Esri Apps** - Support for enterprise logins is listed below (still investigating...).
  * Activity Dashboard: **NO**
  * Collector: Yes
  * Community/Business Analyst: **NO** (Yes, via undocumented URL parameter)
  * Esri Insights: **NO**
  * Esri Maps for Office: Yes
  * Operations Dashboard: Yes
  * Landscape Apps: **NO**

### Actions for users to complete migration of content to new EL account

1. Spot check items and groups and let the admin know if things look good.
1. Complete the user profile for your new account:
  * Change display name to your full name (it may show an internal username after your first login, depending on the configuration)
  * Upload a professional photo
  * Confirm your profile visiblity is “Everyone (public)"
  * See [here](http://resources.arcgis.com/en/help/arcgisonline/index.html#//010q0000002n000000) for help on how to update your profile.
  * See [here](http://blogs.esri.com/esri/arcgis/2010/06/23/improving-your-arcgis-online-profile/), [here](http://blogs.esri.com/esri/arcgis/2012/06/01/show-your-best-profile/), and [here](http://blogs.esri.com/esri/arcgis/2012/11/28/formatting-agol-profile/) for best practices for making a good profile:
1. Esri Maps for Office
  * Configure Esri Maps for Office (both Excel & PowerPoint) to point to your organization.
    * Open Excel > File menu > Esri Maps > set ArcGIS Connection to http://[yourorg].maps.arcgis.com
    * Repeat previous steps with PowerPoint
1. Notify the administrator that these items are complete
  * Your old account will be deleted within two weeks

### Notes

* URLs for groups will change.
  * This shouldn't affect anything with AGO, but might break and saved/registered bookmarks to groups.
* Some Esri Apps (Community Analyst, Landscape Modeler, etc.) do not (yet) support enterprise logins
  * May still need to keep an ArcGIS account for use with these apps.