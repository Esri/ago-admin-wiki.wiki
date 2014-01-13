## Subscription Setup

_The initial setup and configuration of an ArcGIS Organization is well documented in the **ArcGIS Online Quick Start Guide**, the **"Seven Steps for Success..."** article, and other existing materials.  See the Configuration section of the [Resources](https://github.com/Esri/ago-admin-wiki/wiki/Resources#configuration) wiki page._

### Basemaps
One capability that you may wish to take advantage of is the ability to use custom basemaps that are paired with reference layers.  An example of this is [Esri's Imagery with Labels basemap](http://www.arcgis.com/home/webmap/viewer.html?webmap=413fd05bbd7342f5991d5ec96f4f8b18).  When used as a basemap, your operational layers are added in between the imagery layer and the labels/boundaries layer.

These types of basemaps require special configuration that you can learn about [here](https://github.com/Esri/ago-admin-wiki/wiki/Creating-a-multi-layer-basemap).

## Administrative Roles

_The list below describes the critical administrative roles that must be filled for your ArcGIS Organization to run smoothly. Any or all of these roles may be performed by the same person or multiple people; for example John might be the Primary Administrator, User Manager, and Technical Support Specialist while Marcy and Steve are both tool developers._

_Each role should be assigned to someone, and the assignments should be well known to all members of the organization to define responsibilities, set expectations, and help people understand who to talk to should they have questions or need assistance._

* **Primary Administrator** - responsible party for all organizational administration, delegates responsibility as needed, and coordinates activities of other administrative staff (below)
* **User Manager** - sends new invitations, retires user accounts as people leave and migrates items as needed
* **Quality Manager** - ensures quality of item/group descriptions/thumbnails, sets standards/best practices for item/group descriptions/thumbnails
* **Group Manager** - creates new organizational groups, sets standards/best practices for group usage and ownership
* **Reporting Manager** - runs reports on system usage and credit consumption
* **Tool Developer** - creates software tools and/or scripts to help management of org (knows Python and/or JavaScript or other programming language)
* **Content Curator** - discovers best new items via periodic searches, accepts submissions/suggestions, identifies needs for new layers, maps, and apps
* **Technical Support Specialist** - primary point of contact for anyone that has questions on how to use the system
* **Training Manager** - collects, produces, and makes available training materials to educate new members on basic operation of the system and power users about best practices and tips and tricks.  Also communicates the benefits/impacts of new features and system updates.
* **Authorized Purchaser** - approves the purchase of additional credits/users

## Maintenance Tasks

_The main components of an ArcGIS Organization are **users, items, and groups**.  For each of these components there are maintenance tasks that must be performed to keep an organization uncluttered and optimally useful for the members.  These maintenance tasks also improve the security of your organization and help you get the most value for your service credits._

_The list below also indicates what python scripts/samples are available to help with these tasks in our [ago-tools python library on GitHub](https://github.com/Esri/ago-tools). If you haven't used these tools before, [[Set up your machine for python admin scripting]] first._

### Users
As you rollout or expand access to ArcGIS Online to new individuals or groups you must send new invitations (often in batches) to people who you wish to become members of your organization.  You can invite them one at a time or upload a CSV file of email addresses to send a batch of invitations (see [Inviting users](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Invite_users/010q0000005w000000/)).

Regardless of how you invite new members, they won't all active their accounts immediately; in fact, some may need to be reminded to accept their invitation. Some scripts/samples that can help in these situations are:

  * **[Create Pending Users CSV](https://github.com/oevans/ago-tools/blob/master/samples/createPendingUsersCSV.py)** (_temporary link_) - Creates a CSV file of the email addresses of all un-accepted invitations that you can use to send a reminder email.
  * **[Create User List CSV](https://github.com/Esri/ago-tools/blob/master/samples/createUserListCSV.py)** - Creates a CSV file of all current users that can be easily manipulated in Excel for reporting.  Can easily determine how many users of each role, how many users have joined recently, or who has/hasn't logged in recently.  You can also modify this script to filter the list of users by any of the available response properties (see [REST API help](http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/User/02r3000000m2000000/)).

Admins also often want to add new users to a baseline list of groups so that they have access to content without having to request it; however, users can't be added to a group until they activate their account. This is another task that takes significant time if done manually.  Run this script periodically (depending on the rate at which new users join) to automate providing new users with access to an initial set of baseline groups.

  * **[Add New Users to Groups](https://github.com/Esri/ago-tools/blob/master/samples/addNewUsersToGroups.py)** - Checks for users that have activated their account in the last X days and adds them to a specified list of groups.

If your organization initially utilized ArcGIS Online built-in accounts and then transitions to [enterprise logins](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Set_up_Enterprise_Logins/010q000000vs000000/) you will have to migrate members' items and groups from their old account to their new enterprise login account.  If you have lots of items, groups, and/or users you can automate this process using the script below:

  * **[Migrate Accounts](https://github.com/Esri/ago-tools/blob/master/samples/migrateAccount.py)** - Migrate user1 (old ArcGIS Online account) to user2 (new enterprise login). Reassigns user1's items and groups to user2 and adds user2 to all groups to which user1 is a member.  Can also be run in batch mode by feeding a CSV file with many pairs of accounts.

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