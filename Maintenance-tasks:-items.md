### Retired accounts
When members of your organization leave you'll need to retire their account.  Ideally, you will notify the person that their ArcGIS Online account is about to be retired and they can work with their colleagues to identify items and groups that can be deleted or transferred to another member.  You will not be able to delete the member until all items and groups are deleted or transferred to another member.

In the situation where the member who is retiring needs to transfer all their content to a single user (or to you), you can use the Migrate Account sample.  If you need to transfer items and groups to different users use the second example.

* **[Migrate Account](https://github.com/Esri/ago-tools/blob/master/samples/migrateAccount.py)** - transfer all items and groups from an account or accounts that is/are to be retired
* **[Move Items/Reassign Groups](https://github.com/Esri/ago-tools/blob/master/samples/moveItemsReassignGroups.py)** - Work with items and groups separately if they need to be transferred to different members.

### Enterprise Logins
If you are migrating to using enterprise logins and need to bulk transfer items between existing ArcGIS Online accounts and the new enterprise login accounts see [Enterprise Logins](https://github.com/Esri/ago-admin-wiki/wiki/Maintenance-Tasks%3A-Users#enterprise-logins).

### Find and remove old/unused items
* **[Search All User Items](https://github.com/Esri/ago-tools/blob/master/samples/searchAllUserItems.py)** - (change to filter by date)

### Update service or app URLs
URLs for services and apps may change when servers are retired or renamed and you'll need a way to keep your item records up-to-date with the new names.  The script or tool below will help you make these updates for many items at once.
* **[Update Registered URL For Service Or App](https://github.com/Esri/ago-tools/blob/master/samples/updateRegisteredUrlForServiceOrApp.py)** - 
* Several web app tools on the [Tools page](https://github.com/Esri/ago-admin-wiki/wiki/Tools#web-apps) can also help with this task.