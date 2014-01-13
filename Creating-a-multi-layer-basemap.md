Some basemaps in the Esri basemap gallery have two types of layers:

* **Basemap layer** is drawn on the bottom of the web map
* **Reference layer** is drawn on top of other server-side layers (map services, tiles, etc.), but does not appear in the layer list

An example of this is [Esri's Imagery with Labels basemap](http://www.arcgis.com/home/webmap/viewer.html?webmap=413fd05bbd7342f5991d5ec96f4f8b18).  When used as a basemap, the operational layers are added in between the imagery layer and the labels/boundaries layer.

You may wish to take advantage of this capability in your own custom basemaps.  At this time (Jan 2014), the ability to do this is only exposed through the API; however, one of our community-supported tools (AGO Admin Tools) linked to on the [[Tools]] page will let you easily create one of these multi-layer basemaps via a web app interface.

(_If you want to do this programmatically, you can alternatively use [this piece of python code](https://github.com/tswanson/AGO_AddItem_Basemap/blob/master/addItem.py) to run the addItem operation to create a multi-layer basemap web map item.  The key is to use the **isReference** parameter to specify the reference layer._)