### Things to know before migration to Enterprise Logins

_It's advisable to make members aware of these considerations when finding candidates to migrate to enterprise logins (ELs)._

* **Esri Maps for Office** - Testing (in summer 2014) indicates that layers/maps shared from Excel can no longer be updated once the items have been migrated to the new enterprise login account. The layers will continue to exist in their current form, but if they need to be updated they must be republished (and then any related maps/apps must be updated with the new layers).
* **Desktop** - Testing indicates that hosted layers shared from Desktop can be accessed and updated (i.e., "overwritten") from your new enterprise login account.
* **Group URLs** -  URLs for groups will change. This shouldn't impact many users or workflows, but it might break any saved/registered bookmarks to groups.
* **Esri.com systems** - Systems such as MyEsri, GeoNet, Ideas, etc., which require user information to be useful, do not use enterprise logins since organizations that use enterprise logins manage their user information internally. To use these systems, members with enterprise accounts need to create an Esri Account at http://accounts.esri.com. This account will not be associated with their enterprise AGO account.
* **Esri Apps** - Most Esri Apps support enterprise logins (as of Oct 2014), however, some members may need to keep their ArcGIS Online accounts if there is an app or system they need access to that does not support for ELs. Support for enterprise logins *as of October 2014* is listed below.

  * Explorer (iOS, Mac)
  * Collector
  * Esri Maps for Office
  * Operations Dashboard
  * Activity Dashboard
  * GeoPlanner
  * Esri Insights
  * ArcGIS Pro (beta5+)
  * Landscape Analyst
  * Community Analyst (see note below)
  * Business Analyst (see note below)

Community/Business Analyst support enterprise logins via a URL parameter.  To login with an enterprise account use the following URLs and change "esrifederal" to the short name of your ArcGIS Online organization.

  * http://communityanalyst.arcgis.com/?portal=esrifederal.maps.arcgis.com
  * http://bao.arcgis.com/?portal=esrifederal.maps.arcgis.com

### Actions for members to complete migration of content to new EL account

_It's recommended to send each member an informational email after their account and content have been migrated.  This will familiarize them with the new process for logging in using their new EL account and also inform them of some actions they need to take to ensure their new account works with their apps and is complete.  Below is a sample set of instructions to include in such an email.  **Be sure to replace all placeholders in [brackets] with information specific to your organization**._

> Hello,

> Your ArcGIS Online account has been migrated to a [your organization] enterprise account. All your groups and items have been migrated and your role has been preserved, so nothing other than your login experience will change.

> To log in to ArcGIS Online using your new [organization name] account:

> 1. Go to http://[YourOrg].maps.arcgis.com
> 1. Select the option to log in "Using Your [Organization] Account."
> 1. Enter your credentials, if needed (this step may occur automatically)

> Once you have logged in follow these steps below to complete your migration.

> 1. Spot check items and groups and contact your administrator if you find anything missing or different.
> 1. Complete the user profile for your new account:
>   * Change the display name to your full name (it may show an internal username after your first login, depending on the configuration)
>   * Upload a professional photo and enter a good profile description
>   * Confirm your profile visiblity is “Everyone (public)" [_this is an optional step, you may want to omit it or instruct members to confirm their profile is visible at least to the organization_]
>   * See [here](http://resources.arcgis.com/en/help/arcgisonline/index.html#//010q0000002n000000) for help on how to update your profile.
>   * See [here](http://blogs.esri.com/esri/arcgis/2010/06/23/improving-your-arcgis-online-profile/), [here](http://blogs.esri.com/esri/arcgis/2012/06/01/show-your-best-profile/), and [here](http://blogs.esri.com/esri/arcgis/2012/11/28/formatting-agol-profile/) for best practices for making a good profile
> 1. Esri Maps for Office
>   * Configure Esri Maps for Office (both Excel & PowerPoint) to point to your organization.
>     * Open Excel > File menu > Esri Maps > set ArcGIS Connection to http://[yourorg].maps.arcgis.com
>     * Repeat previous steps with PowerPoint
> 1. Notify the administrator that these items are complete
>   * Your old account will be deleted within [two weeks]

> To log into most Esri apps (e.g., Collector, Explorer, ArcGIS Pro, Activity Dashboard, etc.) using your enterprise account click the “**Sign in with your enterprise login**” link, and provide your organization URL: http://[YourOrg].maps.arcgis.com.

> To log into Community or Business Analyst use the following URLs:

>   * http://communityanalyst.arcgis.com/?portal=[YourOrg].maps.arcgis.com
>   * http://bao.arcgis.com/?portal=[YourOrg].maps.arcgis.com

> Email [your administrator's email] if you have any questions or issues.