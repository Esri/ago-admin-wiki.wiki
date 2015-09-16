### New members

As you rollout or expand access to ArcGIS Online to new individuals or groups you must send new invitations (often in batches) to people who you wish to become members of your organization.  You can invite them one at a time or upload a CSV file of email addresses to send a batch of invitations (see [Inviting users](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Invite_users/010q0000005w000000/)).

If you **Add members automatically without sending an email** or **Send invitations to pre-established usernames**, you can immediately add the new users to groups or change their roles to a role with administrative privileges.

If you **Send invitations for existing users**, members will appear under **Pending Members** on the My Organization page and you will not be able to add them to groups or change their role until they activate their account. These members won't all activate their accounts immediately; in fact, some may need to be reminded to accept their invitation. Some scripts/samples that can help in these situations are:

  * **[Create Pending Users CSV](https://github.com/oevans/ago-tools/blob/master/samples/createPendingUsersCSV.py)** (_temporary link_) - Creates a CSV file of the email addresses of all un-accepted invitations that you can use to send a reminder email.
  * **[Create User List CSV](https://github.com/Esri/ago-tools/blob/master/samples/createUserListCSV.py)** - Creates a CSV file of all current users that can be easily manipulated in Excel for reporting.  Can easily determine how many users of each role, how many users have joined recently, or who has/hasn't logged in recently.  You can also modify this script to filter the list of users by any of the available response properties (see [REST API help](http://resources.arcgis.com/en/help/arcgis-rest-api/index.html#/User/02r3000000m2000000/)).

Admins also often want to add new users to a baseline list of groups so that they have access to content without having to request it; however, users can't be added to a group until they activate their account. This is another task that takes significant time if done manually.  Run this script periodically (depending on the rate at which new users join) to automate providing new users with access to an initial set of baseline groups.

  * **[Add New Users to Groups](https://github.com/Esri/ago-tools/blob/master/samples/addNewUsersToGroups.py)** - Checks for users that have activated their account in the last X days and adds them to a specified list of groups.

### Retiring/removing members
When members of your organization leave you'll need to retire their account. Ideally, you will notify the person that their ArcGIS Online account is about to be retired and they can work with their colleagues to identify items and groups that can be deleted or transferred to another member. You will not be able to delete the member until all items and groups are deleted or transferred to another member. If you need to restrict the user from logging in before you have a chance to transfer their groups/items you can disable the member.

See also the section of [[Maintenance Tasks: Items]] that covers retiring/removing accounts for how to deal with retired users' items.

### Enterprise logins
If your organization initially utilized ArcGIS Online built-in accounts and then transitions to [enterprise logins](http://resources.arcgis.com/en/help/arcgisonline/index.html#/Set_up_Enterprise_Logins/010q000000vs000000/) you will have to migrate members' items, groups, and role from their original account to their new enterprise login account.  If you have many items, groups, and/or users you can streamline this process by following these best practices for [[migrating to enterprise logins]] and using this script:

  * **[Migrate Account](https://github.com/ecaldwell/portal-admin-examples/blob/master/migrateAccount.py)** - New script that also migrates a member's role.  **Added Oct 2014**
    * _Batch version of this script: [batchMigrateAccounts.py](https://github.com/ecaldwell/portal-admin-examples/blob/master/batchMigrateAccounts.py)_ - migrate multiple accounts mapped using a CSV file with 2 columns: old account, new account (added **Sep 2015**)


### Public accounts
Another scenario that you may run into is the need to invite people that have been using Public ArcGIS Online accounts (previously called "Personal" accounts) into your organizational subscription.  See [[Inviting public accounts into organizations]] for guidance on how to deal with this situation.