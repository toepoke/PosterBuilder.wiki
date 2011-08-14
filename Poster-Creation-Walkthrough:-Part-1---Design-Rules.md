In this walk-though we'll be looking at the **ExampleVoucher** which you should find in the solution (within the **PosterDesigns** project).  This is in the **ExampleVoucher** file/class.

The sample creates a special offer voucher for an imaginary  5-a-side football venue.  The premise being that the user has been booking a pitch at the venue for **X** years, and so they qualify for a special offer.  The is what the resulting voucher looks like:

<p align="center">
  <img src="http://dl.dropbox.com/u/1055915/blog/poster-builder/thumbnails/large/voucher-example.png" title="Example voucher"/>
</p>

# ExampleVoucher class

The first point to note is that a poster is implemented as a separate class.  In our source code we have the **ExampleVoucher** class in a separate project file, but this is by no means a requirement.

<p>Each poster is defined by <a href="http://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)">inheriting</a> from the <strong>PosterBuilder.Builder</strong> class with the following declaration.</p>

    public class ExampleVoucher: PosterBuilder.Builder

For those unfamiliar with the subject of inheritance, it's really quite straightforward.  What we're simply saying here is *the ExampleVoucher class should be able to do everything the PosterBuilder.Builder can do (or at least allows us to do)*.

## Constructor

Next is the constructor which has the following code:

    public ExampleVoucher(string templateFilename)
      : base(templateFilename)

The constructor is invoked when we create a new **ExampleVoucher** object and takes a **templateFilename** parameter which tells the class where your template image lives.  The **templateFilename** naturally is the image we'll be drawing on to create our poster, it acts as a starting point.

When supplying the **templateFilename** parameter this will be a location on your filesystem.  If you're using ASP.NET you may need to use the **Server.MapPath** call to get the actual location of your template.

## Properties

The example poster exposes a few properties that will be set from the calling sample web application.

### SpecialOffer

The **SpecialOffer** property specifies what we're offering the recipient of the voucher.  In the image above this is the following wording: *"In celebration, have a pitch at half price this week on us!"*

### OfferFor

This is the name of the recipient of the voucher, in our sample image this is simply *"Fred"*.

### Birthday

The **Birthday** property sets the [DateTime](http://msdn.microsoft.com/en-us/library/system.datetime.aspx) when the recipient first started booking their 5-a-side games with our fictional venue.  

Later we'll use this to build the text *"On Nov 12 it's your pitch birthday.  You've been playing football with us for 56 years!"* on the voucher.

### QRCodeData

The **QRCodeData** property will hold the string that is decoded from the [QR Code](http://en.wikipedia.org/wiki/QR_code) in the image.  If you have a [QR code reader application](http://en.wikipedia.org/wiki/Barcode_reader#Cell_phone_cameras) on your phone you can try and decode the image above yourself.  You should find it decodes to **ynX1nU**.  Why the strange string **ynX1nU**?  More on that later :)

> Please note the we use the [QR Code Library](http://twit88.com/platform/projects/show/mt-qrcode) when building the QR Codes.

## Adding our template editing rules

After the properties you will find the **RegisterAreasOfInterest** method:

    protected override void RegisterAreasOfInterest()

This is where all our *rules* for drawing over our template will be created.  So let's break down each part of this method and look in a little more detail.

### Defaults

The first part of the method tells what the default font properties should be.  For instance the **PosterBuilder** by default uses **Trebuchet MS** font, which isn't what we want.

    Typeface.DEFAULT_FONT_NAME = "Bradley Hand ITC";
    Typeface.DEFAULT_HEX_COLOUR = "#A56BDB";
    Typeface.DEFAULT_FONT_SIZE = 11;

Therefore the above in essence says *unless I say otherwise, use this font name*.  Keep in mind however that these defaults are for *all* posters, not just the we're creating here.  Important to keep in mind if you plan to develop multiple posters.

### Birthday message

The next bit of code in the **RegisterAreasOfInterest** builds up the *"On Nov 12 it's your pitch birthday.  You've been playing football with us for 56 years!"* part of the voucher.

    // roughly number of years since they started playing 
    int years = (int)Math.Ceiling((DateTime.Now - this.Birthday).TotalDays / 365d);

    string birthdayMsg = 
      string.Format("On {0} it's your pitch birthday.  You've been playing football with us for {1} years!",
        this.Birthday.ToString("MMM dd"), years
    );

Here we're simply working out roughly how many years our user has been booking their pitch with us, and then using this to create a personalised message.

### Adding a Caption rule

Next up we get to the part where we start adding our *rules* for drawing on our template.

    Caption hello = 
        new Caption(base.GDI, "#hello", "Hi " + this.OfferFor + ",")
        .TopLeft(5, 65);

This simply draws the *"Hi Fred,"* greeting on our voucher.  The **new Caption** part creates a new text asset for drawing text on an image (see [[the code overview|Code overview]] for more types of asset).

The *base.GDI* tells the **Caption** class what object to use for drawing the caption (the **GDI** is a property of the **Builder** class which is used for drawing on your template).

The **#hello** gives an identifier to the **Caption** we're adding onto the template.  This is not required, however can prove useful when trying to place where your **Caption** will appear on your template (see the info on **DrawGuides** in [code overview|Code overview]] for further details).

Naturally the **"Hi " + this.OfferFor + ","** call sets the **Hi Fred,** text on the voucher.

Finally we come to placing the **Caption** onto your template image using the **TopLeft(5, 65)** call.  This simply states we want our **Caption** to appear **5** pixels in from the left (of the template) and **65** pixels down.  Positioning your Caption in the right place is a bit of trial an error, but sadly unavoidable at this time.

If you decide to try and use the **PosterBuilder** class library (and we hope you do :) ) most of it's usage is in configuring what should be drawn on your poster.  With this in mind it's worth looking at another one.

### Adding a QRCode rule

Let's have a look at adding another type of asset, a [QR Code](http://en.wikipedia.org/wiki/QR_code).  

    QRCode qrCode = 
      new QRCode(base.GDI, "#qrCode", this.GenerateQRCodeData())
        .TopLeft(350, 75)
        .Scale(2)
        .Version(4);

We won't repeat the part we've already covered above (see more on the **GenerateQRCodeData** call below), only to say that the **.Scale(2)** call simply says we want to *scale up* the size of the image so it's more readable.  

The **.Version(4)** call tells our [API](http://en.wikipedia.org/wiki/Application_programming_interface) what [QR code version](http://en.wikipedia.org/wiki/QR_code#Data_capacity) to output.  Here we're using version **4** which outputs an image **33x33** pixels in size.  As we have our scaling set to **2**, we should get an image of **66x66** pixels in size on our voucher.

### Adding the rules

Finally at the bottom of the **RegisterAreasOfInterest** method we add all the rules (the **Caption** and **QRCode** objects above) we've defined:

    this.AreasOfInterest.Add(hello);
    this.AreasOfInterest.Add(noticedYourBithday);
    this.AreasOfInterest.Add(offer);
    this.AreasOfInterest.Add(qrCode);

These will store our *rules* until we come to render the image later on.

### GenerateQRCodeData method

Earlier we outlined that the text in the QR code image was a little strange as it decodes to **ynX1nU**. The rational behind this is that you don't want to put something in plain text, e.g. **"Here's a 50% voucher for Fred"** as it would be quite straightforward for someone to build their own QR code to print out.

To prevent this from happening we apply what's know as a [hash function](http://en.wikipedia.org/wiki/Hash_function) which is a one-way algorithm we can apply to our voucher content.  By one-way we mean we cannot convert **ynX1nU** back to what the original text was, we can only convert the voucher text to **ynX1nU**.  So how does this work?  Let's have a look at the 
**GenerateQRCodeData** method.

    public string GenerateQRCodeData() {
      string salt = DateTime.Now.Ticks.ToString();                                   // **[1]**
      string srcCode = this.OfferFor + salt;                                         // **[2]**
      string hash = PosterBuilder.Helpers.ConversionHelpers.GetHashValue(srcCode);   // **[3]**

      this.QRCodeData = hash.Substring(0, 6);                                        // **[4]**

      return this.QRCodeData;                                                        
    }

Firstly we retrieve some semi-random piece of information which will force the content of our QR code to be unique (so if **Fred** downloads the same voucher multiple times, each QR code will be different).  

Firstly **[1]** we're used the [DateTime.Ticks](http://msdn.microsoft.com/en-us/library/system.datetime.ticks.aspx) method, but you could employ your own algorithm.

Next **[2]** we concatenate the **Ticks** to the **OfferFor** text.  We then call a helper method (**[3]**) in the solution to create the funny **ynX1nU** code.  This helper method employs an [SHA1](http://en.wikipedia.org/wiki/SHA-1) hash function, but again you could use a different one.

Finally (**[4]**) we take the first **6** characters from the hash.  The actual hash returned is about 40 characters in length, but we want something short and sweet we can just show to the person at the 5-a-side venue.  

There is a small risk we could end with a second person having the same voucher code, but this isn't an issue as we can verify the person with the voucher at our fictional 5-a-side venue.

One final point to note is that the **QRCodeData** property is set with the code we have generated.  This is so your web application can save the generated code to a database (or some other persistent storage).  Remember the code will change each time it's generated and we need to know what was generated for when the voucher is presented at the venue (so we can verify we generated the voucher and it wasn't drawn by someone being naughty).

The above simply stores the *rules* we've created at the top of the method.  Now we've created our *rules*, let's look at [[rendering our image|Poster-Creation-Walkthrough:-Part-2---Our-UI]].
