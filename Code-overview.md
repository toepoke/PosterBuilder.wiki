The purpose of this page is to just give a brief run-down of the *PosterBuilder* project in the solution, outlining how it's constructed and works as this performs the grunt of the work.

If you're only interested in creating your own poster, I suggest you look at the [[Walking through creating your own poster|Poster-Creation-Walkthrough:-Part-1---Design-Rules]] instead.  For those interested in the behind the scenes stuff, please download the source code, open the solution and follow along.

# Classes

The full classes (minus some helpers) are as follows:

<a href="https://cdn.rawgit.com/toepoke/PosterBuilder/178248cf/thumbnails/large/map-example-rendered.png"><img src="https://cdn.rawgit.com/toepoke/PosterBuilder/178248cf/thumbnails/small/class-diagram.png"></a>

## Builder namespace

### Builder class

The **Builder** class for storing and applying the drawing *rules* (for want of a better word) like *draw this text here* and *add QR code here*, etc.

This is an *abstract* class insofar you implement a class which inherits from the **Builder** class.  You then override the **RegisterAreasOfInterest** method to defines your *rules*.

At some point you would then call the **Render** method which returns an image with your *rules* applied (see [[Walking through creating your own poster|Poster-Creation-Walkthrough:-Part-1---Design-Rules]] for more details on where all this integration is applied).

### ImgFormat class

The **ImgFormat** class acts as a subset of the [.NET GDI Image](http://msdn.microsoft.com/en-us/library/system.drawing.imaging.imageformat.aspx) class.  The GDI version supports a whole range of image types, but we're only interested in some of them.  

The images types that are available by the builder are held in the **SupportedTypes** enum and are as follows:

- Bitmap
- Gif
- Jpeg
- Png

Each has their own [advantages and disadvantages](http://en.wikipedia.org/wiki/Graphics_file_format).

### Typeface class

The **Typeface** class is used for defining *rules* around how text should be displayed on a template.  The following properties area available.

- FontName : The font to be used, e.g. "Arial", "Times New Roman", etc.
- FontSize : The size the font should be displayed in on your template.
- FontStyle : Additional styles to add, e.g. bold, underline, etc.
- FontColour : The colour to draw your text in, this is hex value, #00ff00 for instance

For obvious reasons the **Typeface** class is only used by the **Caption** asset (see below for more details).

## Assets namespace

The **Assets** namespace holds all the objects that can be used to implement *rules*.  Collectively these include:

- Position
- Area
- Caption
- Map
- Image

We'll look at each of these in turn.

### Position

The **Position** class sits at the top of the hierarchy of *Assets* that can be used.  This simply stores where on the template image your rule should be implemented.  It's simply the X,Y coordinate from the top left of the template.  

All other classes in the **Assets** namespace inherit from the **Position** class either directly or indirectly as everything needs to be placed at *some* location.

You would not normally use the **Position** class for implementing a *rule*.

### Area

The **Area** class is an extension of the **Position** class (indeed it inherits from it) adding **Width** and **Height** and is used to define an *area* for some content.

One method of note is **DrawGuides**.  This is used to draw a border around the area you have defined.  Positioning can be a bit faffy (onto the template image) and the **DrawGuides** setting can be useful to *see* where the asset is being added.  Also note the **drawDimension** parameter which will output the dimensions being used for the area.

Again, you would not normally use the **Area** class for implementing a *rule*.  

### Caption

The **Caption** class is used to output some text onto the template image.  The **Text** method is simply used to stipulate what text should be printed, with the **TopLeft** method saying where on image the **Caption** should appear.

You can also specify how the text is displayed with the **Typeface** method (see above) to set the Font, colour and size.

The **Caption** has two modes of operation.  The easiest method is to set the **TopLeft** and **Text** methods to say where the text will come out.  

You can also set an **Area** through the **Rect** method.  This is only of use if you want to specify an area larger than the text you want to output because you want to align the text.  For instance you may want three pieces of text output on your page, all centred in the middle.  To do this you would have specify three **Caption**s, each with the same width and set the **HorizontalAlignment** method to **Center**.

### Image

The **Image** class is used to add another image onto your template image.  Again you have to specify the **TopLeft** location, and a file in the constructor when creating the **Image**.

You would not normally use the **Image** for implementing a *rule*.  After all if you have a static image to add you would have it as part of your original template image!  It's use is really to assist with dynamically generated images, as in the QR codes (see below).

### QR Code

The **QRCode** class uses the [QR Code Library](http://twit88.com/platform/projects/show/mt-qrcode) from <http://twit88.com> for adding a [QR Code](http://en.wikipedia.org/wiki/QR_code) image onto the template.  

This can be very useful for providing a unique link or code on your poster than the user can then decode onto their phone (via the camera) without having to type anything (which can be fiddly on a mobile phone).

The methods of the class should be quite self-explanatory against the information on [Wikipedia](http://en.wikipedia.org/wiki/QR_code), so I'll only expand here where deemed useful.

The **Scale** property merely increases the size of the rendered QR code to make it easier to see/decode. 

### Map

Finally, the **Map** class uses the [Google static maps API](http://maps.googleapis.com/maps/api/staticmap) to draw a map onto the template.

Again the methods on the class are quite self-explanatory, but one worthy of note is the **Centre** method.  This stipulates where the map should be centred, i.e. what location you want shown.  This method takes either a set of [latitude](http://en.wikipedia.org/wiki/Latitude)/[longitude](http://en.wikipedia.org/wiki/Longitude) or a location to (string) search for, for example **Wembley Stadium, London**.



