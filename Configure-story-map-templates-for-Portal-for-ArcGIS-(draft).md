Story map templates that are available for download at the [Storytelling with Maps site](http://storymaps.esri.com) are configured to use ArcGIS Online and must be re-configured if you wish to use them with an instance of Portal for ArcGIS.  This page described specific configuration that must be done to ensure the app template works with your Portal.  Be sure to read the readme.pdf file that comes with each story map app template to understand general configuration of each story map template.

Note: To be able to reference all photos and links in the story map, make sure all your links reference locations within your firewall.

To configure the template with Portal for ArcGIS, open the index.html file in a text editor.

1. Find the **HEADER section** of the index.html file (look for the <head> tag) and change the links to reference css files pointing to serverapi.arcgisonline.com.  Make the changes described [in this gist](https://gist.github.com/oevans/5902334).
2. In the **CONFIG section** of index.html and make the changes described [in this gist](https://gist.github.com/oevans/5902621).
3. Find the  **init() function** and make the changes described [in this gist](https://gist.github.com/oevans/5902645).
4. Place the folder which contains your modified story map app code into your web server and determine the URL.
5. Create an application item in your portal using the URL from step #4 and add that item to your Portal's Application Templates Group.

See this sample [index.html file](https://gist.github.com/oevans/5902475).