## Introduction:
Story map templates come configured with ArcGIS online and need to be configured to be used with a portal. Please read the readme.pdf file to understand how to configure a story map template.
In order to be able to reference all photos and links in the story map, make sure these reference locations within your firewall.

In order to configure the template with a portal, please open the index.html file in a text editor.
Navigate to the “header section” and look for links the reference css files pointing to arcgisonline. 

For example: 
`<link rel="stylesheet" type="text/css" href="http://serverapi.arcgisonline.com/jsapi/arcgis/3.2/js/esri/css/esri.css" />
<link rel="stylesheet" type="text/css" href="http://serverapi.arcgisonline.com/jsapi/arcgis/3.2/js/dojo/dijit/themes/claro/claro.css">
<link rel="stylesheet" type="text/css" href="colorbox/colorbox.css">
<link rel="stylesheet" type="text/css" href="css/style.css">`

Change the references to the portal of your choice:
`<link rel="stylesheet" type="text/css" href="https://<Your Server Name Goes Here>/arcgis/home/js/esri/css/esri.css">
<link rel="stylesheet" type="text/css" href="https:// <Your Server Name Goes Here>/arcgis/home/js/dojo/dijit/themes/claro/claro.css" />
<link rel="stylesheet" type="text/css" href="colorbox/colorbox.css">
<link rel="stylesheet" type="text/css" href="css/style.css">
=====================================================================================
==========================================================================================================================================================================
<script type="text/javascript" src="lib/jquery-1.7.2.min.js"></script>
<script type="text/javascript" src="lib/common/helper_functions.js"></script>
<script type="text/javascript">var djConfig = {parseOnLoad: true};</script>
<script type="text/javascript" src="https:// <Your Server Name Goes Here>/arcgis/jsapi/jsapi"></script>
<script type="text/javascript" src="colorbox/jquery.colorbox-min.js"></script>
<script type="text/javascript" src="lib/jquery.animate-colors-min.js"></script>`

and navigate to the “config section” of the file. 

In the config section, add the following line above the existing code:
var SHARINGURL =   “http://<Your Portal Name>/sharing/content/items” ;

Now in the function “init( )” add the line:
Esri.arcgis.utils.arcgisURL = SHARINGURL

Now your index.html file will look something like this:

/******************************************************
********************  config section ******************
*******************************************************/
var SHARINGURL = "http:// <Your Portal Name>/sharing/content/items";
var	WEBMAP_ID = "83162e07594641e28ff4f57fb4dc644b";
var	BOOKMARKS_ALIAS = "Locations";
var COLOR_ORDER = "blue,red,green"; // will only use as many colors as you have content (point) layers
var BINGMAPS_KEY = "";
					
/******************************************************
******************** app variables ********************
*******************************************************/

var COLOR_SCHEMES = [
					{iconDir:"blue",iconPrefix:"NumberIconb",color:"#177ff1"},
					{iconDir:"red",iconPrefix:"NumberIcon",color:"#fd2d29"},
					{iconDir:"green",iconPrefix:"NumberIcong",color:"#22880d"},
					{iconDir:"purple",iconPrefix:"IconPurple",color:"#9c46fd"}
					];
					
var COLOR_DIM = "#E7E7E7";
var COLOR_FULL = "#FFFFFF";
	
var _contentLayers = [];

var _isMobile = isMobile();

var _map;

var _bookmarks;

var _layerCurrent;

var _selected;

var _initExtent;

var _dojoReady = false;
var _jqueryReady = false;

/******************************************************
************************* init ************************
*******************************************************/

dojo.addOnLoad(function() {_dojoReady = true;init()});
jQuery(document).ready(function() {_jqueryReady = true;init()});

/* init comes in two parts because of async call to 
   createMap. */

function init() {
	
	if (!_jqueryReady) return;
	if (!_dojoReady) return;
	esri.arcgis.utils.arcgisUrl = SHARINGURL;
…

Place the folder which contains your story map into your web server. 