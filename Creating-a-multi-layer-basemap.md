Some basemaps in the Esri basemap gallery have two types of layers:

* **Basemap layer** is drawn on the bottom of the web map
* **Reference layer** is drawn on top of other server-side layers (map services, tiles, etc.), but does not appear in the layer list

The AGO Admin Tools web app linked to on the [[Tools]] page will let you easily create one of these multi-layer basemaps.

(_If you want to do this programmatically, you can use [this piece of python code](https://github.com/tswanson/AGO_AddItem_Basemap/blob/master/addItem.py) to run the addItem operation to create a multi-layer basemap web map item.  The key is to use the **isReference** parameter to specify the reference layer._)