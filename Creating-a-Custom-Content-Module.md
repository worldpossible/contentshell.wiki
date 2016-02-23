# Collect content in compatible file formats

Each RACHEL module can essentially be thought as 1) a copy of as website **or** 2) a collection of PDFs, movies, pictures, textbooks, etc.

# Bare necessities

To add a set of content to RACHEL, you need 2 basic pieces:

**1.Content.**

RACHEL systems are fairly flexible in the content you can load on them.  For basic content, you can survive with just loading your PDFs, movies, pictures, and other content directly into a folder within the web root folder.  For this example, I am going to create a RACHEL _module_ (we call them _modules_) with 5 videos and a student assessment PDF.  Here they are on my Windows Computer:

[List of Files in LEARN_TO_READ](https://raw.githubusercontent.com/rachelproject/contentshell/master/demo1.PNG)


**2. An index.htmlf file.**  

The main RACHEL page with the collection of modules searches for an index.htmlf file.  If you've never created one before, you are best off copying one from an existing content module and editing the text inside it to point to your content.  This requires editing both the text so it makes sense for your module, the image file that should show up to the left of your module, and the links (also known as href="_) in an existing htmlf file.

**1.Content.**

RACHEL systems are fairly flexible in the content you can load on them.  For basic content, you can survive with just loading your PDFs, movies, pictures, and other content directly into a folder within the web root folder.

**what's a web root folder?**

A web root folder is the area all content is stored.  

On the raspberry pi, this is in /var/www/modules
On the intel CAP, this is /media/RACHEL/rachel/modules
On the USB, this is in /var/www/modules

**what?**
OK, here's the idea.  Create a folder on your desktop and title it whatever you want.  Include in that folder all of the content you want to be loaded on your RACHEL.  For the sake of this demonstration, I am going to call this folder LEARN_TO_READ.  Within LEARN_TO_READ let's just assume I have 11 PDF files, 2 videos, and 6 pictures.

Now, what else do I need?  I need an index.htmlf file.  You can create one by opening Microsoft notepad.

I need to get folder LEARN_TO_READ into the "web root folder" we just talked about above.  For a Windows computer and a Windows USB stick, just drag LEARN_TO_READ into the folder found at var -> www -> modules.  