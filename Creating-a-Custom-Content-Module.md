# BASIC

## Collect content in compatible file formats

Each RACHEL module can essentially be thought as 1) a collection of PDFs, movies, pictures, textbooks, etc. **or** 2) a copy of a website 

## Prepare the content set

To add a set of content to RACHEL, you need 3 basic pieces:

**1.Content.**

Content is usually PDFs, pictures, or videos that you have collected.  As an example, I am going to create a RACHEL _module_ (we call them _modules_) with 5 videos and a student assessment PDF.  Here they are on my Windows Computer:

![List of Files in LEARN_TO_READ](https://raw.githubusercontent.com/rachelproject/randomfiles/master/images/demo1.PNG)

Now, to make this folder accessible on my RACHEL system, I'm also going to need:

**2. An index.htmlf file.**  

Index.htmlf files are the core of RACHEL organization.  An index.htmlf file tells the RACHEL homepage "hey, there is content here."  To create an index.htmlf file, you can open up Microsoft Notepad or Word and paste the following in:


```<div class="indexmodule">```

	
```<!-- ONLY change the text LEARN_TO_READ line below.  You will need to change LEARN_TO_READ two times.  The other text is called "HTML" coding.  If you don't know what it is, leave it ALONE. -->```
    
```<a href="<?php echo $dir ?>/"> <img src="<?php echo $dir ?>/LEARN_TO_READ.PNG" alt="LEARN_TO_READ"> </a>```


```<!-- Replace the text beginning with "Put.." and ending with "..content" The other text is called "HTML" coding.  If you don't know what it is, leave it ALONE. -->```

```<h2><a href="<?php echo $dir ?>/">Put a title here that identifies your content</a></h2>```


```<!-- Replace the text beginning with "Put.." and ending with "..content" The other text is called "HTML" coding.  If you don't know what it is, leave it ALONE. -->```
   
```<p>Put a long description here that tells users about the content</p>```
	
```   </br>```
</div>
```

This is what my page looks like in notepad

![demo2](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo2.PNG)

Now, you must SAVE AS index.htmlf in your file folder LEARN_TO_READ (or whatever your folder is called.  you must save it as index.htmlf):

![index.htmlf saving](https://raw.githubusercontent.com/rachelproject/contentshell/5c198beb7d6747821daf830d70fdf64eccff8863/demo3.PNG)


**3. A small picture to identify the content**

A small picture really classes up your module.  The picture should be in file format .PNG (all caps) and be titled the same name as your folder (e.g. LEARN_TO_READ.PNG).  The picture should be approximately 150 x 150 pixels small.  You can search for a picture on google images.  Add LEARN_TO_READ.PNG to the same folder.

![Placing Icon in Folder](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo4.PNG)

## Load the content folder LEARN_TO_READ into your devices "Web root"

**what's a web root folder?**

A web root folder is the area all content is stored.  

On the raspberry pi, this is in /var/www/modules

On the intel CAP, this is /media/RACHEL/rachel/modules

On the USB, this is in /var/www/modules

There are dozens of ways to get your content folder LEARN_TO_READ into the Web Root of your piece of hardware (including but not limited to FTP, SSH, RSYNC, Copy and Paste).  For more information on Step 3, please visit the individual Github's for the hardware you plan on deploying.  

## Enjoy your content

I have loaded our module LEARN_TO_READ into a RACHEL Deployment.  This is now what viewers of RACHEL see:

![uploaded module](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo5.PNG)

Clicking on the blue title, or the picture of the book, takes me to a list of the content.  This list appears differently on different hardware.  Yours may look slightly different.

![demo6](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo6.PNG)

## Help

If you're not seeing your content, it probably has to do with security permissions.  Security permissions for your Web Root and modules must be very open.  In linux, this means 0777.  You can google search setting folder security permissions to 0777 on XX device and get good help.

## Give Back

If you are creating a module, chances are someone else wants it.  We hope to have libraries specific to countries and regions.  Please e-mail us and let us know if you are creating a module we can share with other.  info@racheloffline.org.  We're a small team and enjoy hearing your stories.
