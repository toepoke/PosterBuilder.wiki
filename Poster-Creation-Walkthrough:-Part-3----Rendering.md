In [[part 2|Poster-Creation-Walkthrough:-Part-2---Our-UI]] we looked at the example web page that let's us change the parameters of our final voucher image.  

We also saw how this constructs a [query string](http://en.wikipedia.org/wiki/Query_string) which forms an image request *back* to the webserver, which then servers our personalised voucher back to the browser and to our recipient.  For convenience let's look at that URL request again, broken down so we can read it a little easier.

    http://localhost/PosterHandler.ashx?
        posterId=3&
        special-offer=In+celebration%2c+have+a+pitch+at+half+price+this+week+on+us!&
        offer-for=Fred&
        birthday=12-11-1955&
        show-guides=False&
        type=Png&
        size=100

Now we know the URL part **http://localhost/PosterHandler.ashx** forms a request back to the webserver which serves our image.  But how does this *magic* work?

## HttpHandler

<p>
When we do a request to a file with a <strong>.ashx</strong> extension we actually do a request to an <a href="http://msdn.microsoft.com/en-us/library/5c67a8bd(v=VS.85).aspx">HttpHandler</a> which routes the request to some other code in our web application.
</p>

In our example the request is routed to the **PosterHandler.ashx** file.  The actual code lives in the code-behind, so open the **PosterHandler.ashx.cs** file and we'll take a look at what's going on.

## PosterHandler class

The **PosterHandler** class is called whenever the **PosterHandler.ashx** file is requested from the webserver.  As we have seen above we add query string parameters telling the **PosterHandler** class how the image should be output.

When a request [to **PosterHandler.ashx**] is made the webserver will route it to the **ProcessRequest** method of the **PosterHandler** class (see below for details of how this happens).

In our class we immediately call the **RenderPoster** method to deal with the request.  First off we inspect the **posterId** query string parameter as this tells us which image template we're building.  As we've seen the voucher example has a **posterId** of **3** so we'll then call the **RenderVoucherExample** method to render our voucher.

### RenderVoucherExample method

We'll walk through this method is more detail, so you may wish to open the **PosterHandler.ashx** file and follow along.

    string templateFilename = ctx.Server.MapPath("./Poster-Templates/voucher-example-template.jpg");

First off we get a reference to where our template image resides on the server.  Note the call to **Server.MapPath** which returns the full filesystem path to the **voucher-example-template.jpg**.  This is important as we need the full path in order to load it later on.

    PosterDesigns.ExampleVoucher voucher = new PosterDesigns.ExampleVoucher(templateFilename);

Next we create our **ExampleVoucher** (which we walked through in [[part 1|Poster-Creation-Walkthrough:-Part-1---Design-Rules]]).  Note we pass in the filename of our template image.

    voucher.SpecialOffer = GetParm(ctx, "special-offer");
    voucher.OfferFor = GetParm(ctx, "offer-for");
    voucher.Birthday = DateTime.Parse(GetParm(ctx, "birthday"));
    voucher.ShowGuides = GetShowGuidesParam(ctx);
    voucher.ShowDimensions = GetShowGuidesParam(ctx);
    voucher.PercentSize = GetSizeParam(ctx);
    PosterBuilder.ImgFormat.SupportedTypes outFmt = GetImageType(ctx);

Here we're just extracting the parameters we'll be using to draw the text on our voucher.  We won't expand on the **GetParm** calls, suffice to say they simply extract and decode the given key from the request.  The **GetImageType** simple converts the **type** parameter from the query string into the equivalent format the **Builder** class expects.

    Helpers.SendPosterToBrowser(voucher, ctx.Response, "your-voucher", outFmt);

The final statement in this method calls a *helper* method which will render the finished image and send the file to the browser, so let's look at what that does.

### Helpers.SendPosterToBrowser method

In the **Helpers.cs** file in the root of the **web** project in the solution holds a couple of methods that are used in all the sample posters.  Again we'll walk through this method.

    resp.ContentType = PosterBuilder.ImgFormat.ToMimeType(outputFormat);

We're nearing the end now, so we're starting to set-up the response that will be sent back to the browser.  Here we're telling the response object to set the correct [ContentType](http://msdn.microsoft.com/en-us/library/system.web.httpresponse.contenttype.aspx), note the call to our **ImgFormat** class which converts the **outputFormat** we've requested from the UI page into the correct content/mime type.  So a format of JPEG would give us a 
[ContentType](http://msdn.microsoft.com/en-us/library/system.web.httpresponse.contenttype.aspx) of **image/jpeg**.

    resp.AddHeader("Content-Disposition", "attachment;filename=" + filename);

This next line tells the response to attach the given filename as an attachment.  This is only needed for downloading the image using the **Download** button on the sample page.  For simplicity I've used the same function for the **Preview** and **Download** buttons.

> If you implement the **PosterBuilder** on your own site to build images inside your pages (rather than downloading) you will want to exclude the **Content-Disposition** header setting above.

    Bitmap bmp = pb.Render();

If you recall from the [[RegisterAreasOfInterest method in part 1|Poster-Creation-Walkthrough:-Part-1---Design-Rules]] we created our *rules* for painting on our template image.  The call to **pb.Render()** calls into the library and now applies those *rules*, returning us a new [Bitmap](http://msdn.microsoft.com/en-us/library/system.drawing.bitmap.aspx) object.

    using (Bitmap bitmap = pb.Render()) {
      using (MemoryStream ms = new MemoryStream()) {
        ImageFormat outFmt = PosterBuilder.ImgFormat.ToImageFormat(outputFormat);  // [1]
        bmp.Save(ms, outFmt);                                                      // [2]
        ms.WriteTo(resp.OutputStream);                                             // [3]
      }
    } 

We now get to the final part of the process.  First **[1]** we convert the requested output type to the [ImageFormat](http://msdn.microsoft.com/en-us/library/system.drawing.imaging.imageformat.aspx) expected by the .NET framework (remember we only support a subset of these).  

Next **[2]** we save the new [Bitmap](http://msdn.microsoft.com/en-us/library/system.drawing.bitmap.aspx) to a [MemoryStream](http://msdn.microsoft.com/en-us/library/system.io.memorystream.aspx) which as the name suggests saves the modified template in memory.  This avoids us having to save the resulting image to the local disk, which is a) much quicker, and b) avoids us hitting any permission issues on the webserver (which can be particularly painful on a [shared host](http://en.wikipedia.org/wiki/Shared_web_hosting_service)).

Finally **[3]** we write the image in the memory stream to the response object.  We will now see the final image at the right hand side of our test page.

![Final preview image](http://dl.dropbox.com/u/1055915/blog/poster-builder/thumbnails/large/final-preview.png)

## HttpHandler configuration

We're still not quite done yet as at the moment our ASP.NET web application doesn't know **PosterHandler.ashx** is accepting any requests.  As you may have guessed we specify this through the **web.config** file.  If you want to play along, open up the **web.config** file in our sample application.

    <system.web>
        <httpHandlers>
            <add verb="*" path="PosterHandler.ashx" type="web.PosterHandler, web" />			
        </httpHandlers>

Near the top of the **web.config** file you will find the above definition, the part we're interested in is the **add** part so let's look at what's being set.

<table border="0">
  <tr>
  <td width="25%">verb="*"</td>  
  <td>The verb is the type of request that should result in your code being called.  This can be limited to <a href="http://en.wikipedia.org/wiki/GET_(HTTP)#Request_methods">GET<a/> or <a href="http://en.wikipedia.org/wiki/POST_(HTTP)">POST</a> request, but here I've left it as any request as this is only a demonstration application.</td>  
  </tr>
  <tr>
  <td>path="PosterHandler.ashx"</td>  
  <td>This tells the webserver that whenever <strong>PosterHandler.ashx</strong> is the subject of the request it should route to our code.</td>  
  </tr>
  <tr>
  <td>type="web.PosterHandler, web"</td>  
  <td>
<p>
Finally the <strong>type</strong> parameter tells the webserver what code should be called when this request is made.  The first part (<strong>web.PosterHandler</strong>) specifies the namespace and class to be called, the second part (<strong>web</strong> the name of the assembly the code lives in (which is usually the same name as the web project, in our case <strong>web</strong>)).
</p>
<p>
Note that we don't have to mention a method or other entry point.  The entry point for a <a href="http://msdn.microsoft.com/en-us/library/5c67a8bd(v=VS.85).aspx">HttpHandler</a> is always the <strong>ProcessRequest</strong> method.
</p>
</td>  
  </tr>
</table>

## Problems

Hopefully we've covered everything with the **PosterBuilder** class library, but if you have any further questions or comments, please [send us a message](https://github.com/inbox/new/toepoke).

Finally if you're interested in the internals of how the class library works, please view the [[code overview|Code-overview]] page.


