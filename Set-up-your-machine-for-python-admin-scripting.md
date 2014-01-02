First, you'll need to do a few things to set up your machine:

1. Install Python (2.7.x) and an enhanced text editor
 * _Python is installed as part of the ArcGIS for Desktop install on Windows, and it's pre-installed on Mac OSX.  Otherwise, you'll have to download and install it yourself._
 * _Recommended (free) text editors are Notepad++ (Windows) or TextWrangler (Mac)_, but there are many other good free/paid editors available.
1. Create a folder for your python files (e.g., c:\python)
 * _Optionally, create subfolders for modules, scripts, working, etc._
1. Add the path of the folder you created in step #2 (e.g., c:\python) to the PYTHONPATH environment variable
 * _See below for details on how to do this on Windows or Mac OSX_
1. Re-start your machine to apply the environment variable change

Now you can start downloading and using python modules.  Here's how you'd get started with the ago-tools module:

1. Download the [Esri\ago-tools python module](https://github.com/Esri/ago-tools) using the "Download ZIP" button in the right sidebar.
1. Unzip the ago-tools-master.zip file to a location in c:\python and rename the unzipped folder to remove dashes (e.g., c:\python\modules\agoTools)
1. Open a Python window
 * _Windows - Start Menu > launch IDLE (Python GUI) or Python Command Line_
 * _Mac OSX - launch Terminal app > type `python`_
1. At the Python prompt, type `from agoTools.admin import Admin`
1. If you don't get an error, you have successfully set up your machine to use this library!
 * _If you do get an error, check to see that your PYTHONPATH variable has the correct path to your agoTools folder, and recheck the other instructions above._

Now you can try the simple example below that gets the list of all users in your organization and then prints out the username of the first one. Type one line at a time at your python prompt and hit ENTER (no need to type comments -- the # and what follows). In the first line, replace < your_admin_username > with your ArcGIS Online administrative account username (but do **not** replace username in the other lines).

```python
agoAdmin = Admin('<your_admin_username>')  # logs into your account and gets a token
users = agoAdmin.getUsers()     # gets information on all users in your organization
user1 = users[0]                # grabs information about the first user in the list
print user1['username']         # prints the username of the first user

# set up a loop to print all usernames
# indent the second line by 4 spaces and hit <ENTER> twice to run the loop
for user in users:              # loop through all users and...
    print user['username']          # print each username 
```



***

**How to permanently add a path to PYTHONPATH environment variable**

_Windows_

1. Right-click My Computer
2. Advanced System Settings > Advanced tab > Environment variables...
3. Under System Variables Add... (or Edit... if PYTHONPATH already exists)
 * Variable name: PYTHONPATH
 * Variable value: [add your path here, e.g., c:\Python\Modules]
4. Restart your machine

_Mac_

1. Open up Terminal
2. Type open .bash_profile
3. In the text file that pops up, add this line at the end: export PYTHONPATH=$PYTHONPATH:foo/bar
 * Replace foo/bar with your path, e.g., ~/Documents/Python/Modules
4. Save the file, restart the Terminal, and you're done