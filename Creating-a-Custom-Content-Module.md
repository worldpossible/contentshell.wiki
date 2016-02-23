# Collect content in compatible file formats

Each RACHEL module can essentially be thought as 1) a collection of PDFs, movies, pictures, textbooks, etc. **or** 2) a copy of a website 

# Bare necessities

To add a set of content to RACHEL, you need 2 basic pieces:

**1.Content.**

Content is usually PDFs, pictures, or videos that you have collected.  As an example, I am going to create a RACHEL _module_ (we call them _modules_) with 5 videos and a student assessment PDF.  Here they are on my Windows Computer:

![List of Files in LEARN_TO_READ](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo1.PNG)

Now, to make this folder accessible on my RACHEL system, I'm also going to need:

**2. An index.htmlf file.**  

Index.htmlf files are the core of RACHEL organization.  An index.htmlf file tells the RACHEL homepage "hey, there is content here."  To create an index.htmlf file, you can open up Microsoft Notepad or Word and paste the following in:


```<div class="indexmodule">```

	
```<!-- ONLY change the text LEARN_TO_READ line below.  You will need to change LEARN_TO_READ three times.  The other text is called "HTML" coding.  If you don't know what it is, leave it ALONE. -->```
    
```<a href="<?php echo $dir ?>/LEARN_TO_READ"> <img src="<?php echo $dir ?>/LEARN_TO_READ.PNG" alt="LEARN_TO_READ"> </a>```


```<!-- Change LEARN_TO_READ to the same folder as above, and replace the text beginning with "Put.." and ending with "..content" The other text is called "HTML" coding.  If you don't know what it is, leave it ALONE. -->```

```<h2><a href="<?php echo $dir ?>/LEARN_TO_READ">Put a title here that identifies your content</a></h2>```


```<!-- Replace the text beginning with "Put.." and ending with "..content" The other text is called "HTML" coding.  If you don't know what it is, leave it ALONE. -->```
   
```<p>Put a long description here that tells users about the content</p>```
	
```   </br>```
</div>
```

This is what my page looks like in notepad

![demo2](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo2.png)

Now, you must SAVE AS index.htmlf in your file folder LEARN_TO_READ (or whatever your folder is called.  you must save it as index.htmlf):

![index.htmlf saving](https://raw.githubusercontent.com/rachelproject/contentshell/5c198beb7d6747821daf830d70fdf64eccff8863/demo3.PNG)


**3. A small picture to identify the content**


# Place the Content in your RACHEL Deployment Web Root

**what's a web root folder?**

A web root folder is the area all content is stored.  

On the raspberry pi, this is in /var/www/modules
On the intel CAP, this is /media/RACHEL/rachel/modules
On the USB, this is in /var/www/modules

**what?**
OK, here's the idea.  Create a folder on your desktop and title it whatever you want.  Include in that folder all of the content you want to be loaded on your RACHEL.  For the sake of this demonstration, I am going to call this folder LEARN_TO_READ.  Within LEARN_TO_READ let's just assume I have 11 PDF files, 2 videos, and 6 pictures.

Now, what else do I need?  I need an index.htmlf file.  You can create one by opening Microsoft notepad.

I need to get folder LEARN_TO_READ into the "web root folder" we just talked about above.  For a Windows computer and a Windows USB stick, just drag LEARN_TO_READ into the folder found at var -> www -> modules.  