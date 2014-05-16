_This hack lets you create a home page where the banner image and homepage are in perfect alignment (e.g., see [Iowa DOT's home page](http://iowadot.maps.arcgis.com/home/))._

**NEW** - you can also try [this alternate method](https://github.com/Esri/ago-admin-wiki/issues/6#issue-33688256) of creating a seamless background image. (**added 2014 May 16**)

Procedure:

1. Find a big image to use for the background
2. Apply the background image to the org
3. Apply a generic 960 x 470 image to the banner
4. Screen shot the org
5. Open the background image in GIMP or Photoshop and save as a new document
6. Paste the screen shot into a new layer in GIMP/PS
7. Use transparency to get the screen shot to exactly overlay the background image
8. Crop to the banner
9. Turn off / delete the banner layer.
10. Mod as necessary and save the new banner.
11. Expand the DIV to 472 to get rid of weird curves at bottom
 
A few other things to consider:

1) Turning off the background image repeat property in the css  (good for wide screen monitors):
```css
.esri {
    background-repeat: no-repeat !important;
}
```

2) Changing color of links at bottom:
```css
.esriItemLinks a, .esriItemLinks a:link, .esriItemLinks a:hover, .esriItemLinks a:active, .esriItemLinks a:visited {
    color: #ffffff;
}
```

3) Setting a background color behind the background image (again, good for wide screen monitors):
```css
.esri {
    background-color: #ffffff !important;
}
```

4) Manually set a gradient along the left, right, and bottom of the background image to fade to the defined background color.

5) Remove footer line:
```css
<style>#page-border.footer{border-top:0 px !important}</style>
```