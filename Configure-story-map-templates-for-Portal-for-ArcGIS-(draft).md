Story map templates that are available for download from the [Storytelling with Maps template gallery](http://storymaps.esri.com/templategallery/) are configured to use ArcGIS Online and must be re-configured if you wish to use them with an instance of Portal for ArcGIS.

This page describes the specific configuration that must be done to ensure the app template works with your Portal.  Be sure to read the readme.pdf file that comes with each story map app template to understand general configuration of each story map template.

_Note: To be able to reference all photos and links in the story map, make sure all your links reference locations within your firewall._

To configure the template with Portal for ArcGIS, open the index.html file in a text editor.

1) Find the **HEADER section** of the index.html file (look for the < head > tag) and make the changes described [in this gist](https://gist.github.com/oevans/5902334).

```
<!-- Replace these lines -->
<link rel="stylesheet" type="text/css" href="http://serverapi.arcgisonline.com/jsapi/arcgis/3.2/js/esri/css/esri.css" />
<link rel="stylesheet" type="text/css" href="http://serverapi.arcgisonline.com/jsapi/arcgis/3.2/js/dojo/dijit/themes/claro/claro.css">
<script type="text/javascript" src="http://serverapi.arcgisonline.com/jsapi/arcgis/?v=3.2"></script>

<!-- With these lines -->
<link rel="stylesheet" type="text/css" href="https://<YOUR WEB SERVER NAME HERE>/arcgis/home/js/esri/css/esri.css">
<link rel="stylesheet" type="text/css" href="https://<YOUR WEB SERVER NAME HERE>/arcgis/home/js/dojo/dijit/themes/claro/claro.css" />
<script type="text/javascript" src="https://<YOUR WEB SERVER NAME HERE>/arcgis/jsapi/jsapi"></script>
```

2) In the **CONFIG section** of index.html and make the changes described [in this gist](https://gist.github.com/oevans/5902621).

```
/*In the config section, add the following line above the existing code */
 
var SHARINGURL = "http://<YOUR WEB SERVER NAME HERE>/sharing/content/items" ;
```

3) Find the  **init() function** and make the changes described [in this gist](https://gist.github.com/oevans/5902645).

```
function init() {
  
	if (!_jqueryReady) return;
	if (!_dojoReady) return;
	
	esri.arcgis.utils.arcgisUrl = SHARINGURL;  // ***ADD THIS LINE***
 
	if (getParameterByName("webmap") != "") {
		WEBMAP_ID = getParameterByName("webmap");
	} 

...

}
```

4) Place the folder which contains your modified story map app code into your web server and determine the app's URL.

5) Create an application item in your portal using the URL from step #4 and add that item to your Portal's Application Templates Group.

For reference, in step 1 you are changing the css file reference links that are pointing to serverapi.arcgisonline.com, and in steps 2-3 you are creating a variable for your Portal's URL and setting it to be called in the init() function instead of ArcGIS Online.

See this sample [index.html file](https://gist.github.com/oevans/5902475).