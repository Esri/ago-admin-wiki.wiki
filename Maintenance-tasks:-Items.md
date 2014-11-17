### Retiring/removing accounts
In the situation where a member who is retiring needs to transfer all their content to a single user (or to you), you can use the Migrate Account sample.  If you need to transfer items and groups to different users use the second example.

* **[Migrate Account](https://github.com/Esri/ago-tools/blob/master/samples/migrateAccount.py)** - transfer all items and groups from an account or accounts that is/are to be retired
* **[Move Items/Reassign Groups](https://github.com/Esri/ago-tools/blob/master/samples/moveItemsReassignGroups.py)** - Work with items and groups separately if they need to be transferred to different members.

### Find and remove old/unused items
Old or unused items consume storage space and clutter search results, so it is recommended to periodically find these items and remove them from your organization. 
* **[Search All User Items](https://github.com/Esri/ago-tools/blob/master/samples/searchAllUserItems.py)** - (modify this script to filter by date)

### Update URLs for service or app items
URLs for services and apps may change when servers are retired or renamed and you'll need a way to keep your item records up-to-date with the new names.  The script or tool below will help you make these updates for many items at once.
* **[Update Registered URL For Service Or App](https://github.com/Esri/ago-tools/blob/master/samples/updateRegisteredUrlForServiceOrApp.py)** - 
* Several web app tools on the [Tools page](https://github.com/Esri/ago-admin-wiki/wiki/Tools#web-apps) can also help with this task.
* Here is a specific [procedure](https://gist.github.com/oevans/c03dc2f72bb7c0d1539a) to migrate web maps that used the beta version of the dark grey canvas basemap to the final release production services.

_Note, you can avoid having to update service URLs in web maps by using [CNAMEs](http://en.wikipedia.org/wiki/CNAME_record) for your GIS server machines. CNAMEs are basically server name aliases that are added to your DNS by your IT department (e.g., myGISserver.m.com for 50.12.234.12). When a server is migrated to new hardware simply update the CNAME reference to point to the new server and all service URLs will remain the same so web map and other service references do not need updating._

### Migrating to enterprise logins
If you are migrating to using [enterprise logins](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Set_up_Enterprise_Logins/010q000000vs000000/) and need to bulk transfer items between existing ArcGIS Online accounts and the new enterprise login accounts see [the user maintenance tasks page](https://github.com/Esri/ago-admin-wiki/wiki/Maintenance-Tasks%3A-Users#enterprise-logins).