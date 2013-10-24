First, you'll need to do a few things to set up your machine:

1. Install Python (2.7.x) and an enhanced text editor like Notepad++ (Windows), TextWrangler (Mac), etc.
2. Create a folder for your python files (e.g., c:\python)
 * Optionally, create subfolders for modules, scripts, working, etc.
3. Add the path to the main folder you created in step #2 (e.g., c:\python) to the PYTHONPATH environment variable
 * See below for details on how to do this on Windows or Mac OSX
4. Re-start your machine to apply the environment variable change

Now you can start downloading and using python modules.  Here's how you'd get started with the agoTools module:

5. Download agoTools python module to your modules directory
5. 

**How to permanently add a path to PYTHONPATH environment variable**

_Windows_

1. Right-click My Computer
2. Advanced System Settings > Advanced tab > Environment variables...
3. Under System Variables Add... (or Edit... if PYTHONPATH already exists)
 * Variable name: PYTHONPATH
 * Variable value: [add your path here, e.g., c:\Python\Modules]

_Mac_

1. Open up Terminal
2. Type open .bash_profile
3. In the text file that pops up, add this line at the end: export PYTHONPATH=$PYTHONPATH:foo/bar
 * Replace foo/bar with your path, e.g., ~/Documents/Python/Modules
4. Save the file, restart the Terminal, and you're done