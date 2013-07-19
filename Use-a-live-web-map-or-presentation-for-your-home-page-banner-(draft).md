This technique embeds a live web map in the banner area of your organization's home page.  See this [example].  You can do this with a web map or a web map presentation (authored in ArcGIS Explorer Online) by following the steps below.

1. My Organization > Edit Settings > Home Page tab > Banner section > select Custom design radio button
1. Delete image and text in the Banner input box
1. Click the "View HTML Source" button (the last button on the input box toolbar) -- **this step is critical**, if you just paste in code in the normal view it won't be parsed as HTML.
1. The code to paste in this box is in the code block below; however, you'll need to replace the **src** attribute with the URL for your public web map/presentation:
    * Open your web map, then go to Share, click **Everyone (public)**, click **Embed in Website** and copy the URL in the **src** attribute.

```
<embed height="470" src="http://www.arcgis.com/home/webmap/embedViewer.html?webmap=[WEBMAPID]" type="text/html" width="960"></embed>
```

Adjust **height** attribute in the <embed> tag as needed.  Below are some good window heights to use in various situations:
* large presentation = 500
* small presentation = 
* large web map
* small web map