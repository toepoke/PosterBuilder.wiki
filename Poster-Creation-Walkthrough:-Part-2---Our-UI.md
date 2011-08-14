In [[Part 1|Poster-Creation-Walkthrough:-Part-1---Design-Rules]] we looked at setting up the rules for changing a template image.  If you haven't read [[Part 1|Poster-Creation-Walkthrough:-Part-1---Design-Rules]] yet, I suggest you start there and come back.  If you're still here, Part 2 looks at delivering the modified image to the end-user, which in our case is the browser.

As stated in [[Part 1|Poster-Creation-Walkthrough:-Part-1---Design-Rules]] we're looking at the voucher sample for printing a special offer voucher for an imaginary 5-a-side football venue.  The premise being that our user has been booking a pitch at the venue for **X** years, so we're giving them a unique ticket with 50% off the usual price.  

<table border="0">
 <tr>
  <td width="70%">
   <p>
    The voucher sample provides a simple user interface to show how the poster can be programming changed.  All the samples use a similar interface.  The <strong>Poster Variables</strong> area can be changed to give different text on your voucher; feel free to run up the sample code and have a play.
   </p>
   <p>
    To view the voucher, simply click the <strong>Preview</strong> or <strong>Download</strong> button.  
   </p>
   <p>
Moving on we'll look at the code we need to download our personalised voucher. We'll concentrate on how the <strong>Preview</strong> button works (the <strong>Download</strong> is quite similar).
   </p>
   <p>
I won't go into detail on the <strong>voucher-example.aspx</strong> page, there's nothing there that should be unfamiliar with anyone who has done any ASP.NET development before.  So please open the <strong>voucher-example.aspx.cs</strong> code-behind page and we'll walk though how it works.
   </p>
  </td>
  <td width="30%">
    <a href="http://dl.dropbox.com/u/1055915/blog/poster-builder/thumbnails/small/ui.png">
     <img src="http://dl.dropbox.com/u/1055915/blog/poster-builder/thumbnails/large/ui.png" title="Sample web page UI" />
    </a>
  </td>
 </tr>
</table>

In the code-behind file you'll find three methods, but we're only going to look at the two that drive the **Preview** button.

## Preview Button Click Handler

    void Preview_Click(object sender, EventArgs e) {
        // Now we just set the image source on the right hand side, and let the HttpHandler do the rest
        Poster.ImageUrl = GetPosterURL();
        Poster.Visible = true;
    } // MakePoster_Click

The click handler for the **Preview** button is quite simple.  On the **.aspx** page there is a [asp:Image](http://msdn.microsoft.com/en-us/library/system.web.ui.webcontrols.image.aspx) control and we just set the URL of the image to whatever the **GetPosterURL** method returns and make the image control visible on the page.  

## GetPosterURL

The **GetPosterURL** method allocates a URL to the image control we spoke of above, so let's have a look at the URL it's building.

    private string GetPosterURL() {
        const int PosterID = 3;
        StringBuilder posterUrl = new StringBuilder();

        posterUrl.Append("PosterHandler.ashx?");
        posterUrl.AppendFormat("posterId={0}", PosterID); 
        posterUrl.AppendFormat("&special-offer={0}", HttpUtility.UrlEncode(SpecialOffer.Text) );
        posterUrl.AppendFormat("&offer-for={0}", HttpUtility.UrlEncode(OfferFor.Text) );
        posterUrl.AppendFormat("&birthday={0}", HttpUtility.UrlEncode( Birthday.Text ) );
        posterUrl.Append("&");
        posterUrl.Append(PosterRendering.ToQueryString());

        return posterUrl.ToString();
    } // GetPosterURL

In essence we're building up a URL and [query string](http://en.wikipedia.org/wiki/Query_string) which makes a query *back* to our web server and makes a request.  It is this request that builds our dynamic voucher.  The URL and query string we're building here is merely providing instructions on how our voucher should be built.  Let's look at the URL in full.

    http://localhost/PosterHandler.ashx?posterId=3&special-offer=In+celebration%2c+have+a+pitch+at+half+price+this+week+on+us!&offer-for=Fred&birthday=12-11-1955&show-guides=False&type=Png&size=100

It's quite long, so we'll break it down into it's constituent parts (i.e. break it down on the & key/value pairs).

<table border="0">
 <tr>
  <th>KEY</th>
  <th>VALUE</th>
  <th>DESCRIPTION</th>
 </tr>

 <tr>
  <td>URL</td>
  <td>PosterHandler.ashx?</td>
  <td>
    The <strong>PosterHandler.ashx</strong> URL forms the page request back to the webserver.  In [[part 3|Poster-Creation-Walkthrough:-Part-3----Rendering]] we'll see how this results in our final image.
  </td>
 </tr>

 <tr>
  <td>posterId</td>
  <td>3</td>
  <td>This is simply an indicator to the server which example is being served up.  <strong>1</strong> being the text example, <strong>2</strong> the map example and finally <strong>3</strong> the voucher (i.e. the one we're interested in).</td>
 </tr>

 <tr>
  <td>special-offer</td>
  <td>In+celebration%2c+have+a+pitch+at
+half+price+this+week+on+us!</td>
  <td>
<p>
This is an <a href="http://msdn.microsoft.com/en-us/library/system.web.httpserverutility.urlencode.aspx">Url encoded</a> version of the <strong>Special Offer</strong> textarea.
</p>
<p>
We have to encode the contents of the special offer to protect our webserver from <a href="http://en.wikipedia.org/wiki/Cross-site_scripting">naughty people</a>.
</p>
  </td>
 </tr>

 <tr>
  <td>offer-for</td>
  <td>Fred</td>
  <td>Again this is just a URL encoded version of the person who the voucher offer is for.</td>
 </tr>

 <tr>
  <td>Birthday</td>
  <td>12-11-1955</td>
  <td>Here we're passing the date when the recipient of the voucher first started booking their pitches at our mythical 5-a-side football venue.</td>
 </tr>

 <tr>
  <td>show-guides</td>
  <td>false</td>
  <td>This parameter instructs the webserver not to draw the guides on the resulting image (which is used for aiding positioning of text, images, etc in the final image.</td>
 </tr>

 <tr>
  <td>type</td>
  <td>Png</td>
  <td>This parameter tells the webserver what type of image should be returned, e.g. Png, Jpeg, etc.</td>
 </tr>

 <tr>
  <td>size</td>
  <td>100</td>
  <td>The final query string parameter tells us what size to make the voucher.  <strong>100</strong> being the full size.  If we wanted half size we'd pass <strong>50</strong> or for double the size, we'd pass <strong>200</strong>.</td>
 </tr>
</table>

Notice that in a *real* system we'd only pass the [identifier](http://en.wikipedia.org/wiki/Unique_key) of the user and build all the text on the server.  Here we're passing the data from our voucher example page in the query string so we can have a play around with the text, and see the changes on our rendered image.

Now we've seen how the data in our webpage is being sent to our server, [[let's look at how this request is processed by the web server to finally render our voucher|Poster-Creation-Walkthrough:-Part-3----Rendering]].
