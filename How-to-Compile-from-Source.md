<a name="Top"></a>**How to Compile from Source Code**

## Sections
1. [Obtaining the Source Code](#Source)
2. [Compiling in Eclipse](#EclipseCompile)

     A. [Importing the Project using the M2E (Maven to Eclipse) Plugin](#M2EImport)

     B. [Importing the Project using the Egit/Github Plugin in Eclipse] (#EgitImport)

     C. Compiling your working project in Eclipse

3. [Compiling with Maven](#CompileMaven)

4. [ATTENTION!](#Attention)

### <a name="Source"></a>Obtaining the Source Code

First, you need to obtain the source code. You can find that here : 

https://github.com/BukkitCodersUnited/paperMail

The link above will bring you to the main github page. This contains mostly unstable builds, but all of the bleeding edge updates and features. It should look like this : 

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/papermailgithub_zps9428cb04.png)

If you already have the Github for Windows App installed, you can go ahead and click "Clone in Desktop" on the right hand side. If you don't, you don't really need it. You can download the latest source anytime with the "Download Zip" button right below the "Clone in Desktop" button. If you use "Clone in Desktop", you will have to locate where Github chooses to store it's repositories on your system. Once you find the folder, you can proceed to the "Compiling in Eclipse" or the "Compiling with Maven" sections, depending on which you prefer. If you downloaded the zip file, once you extract it, find the folder you extracted it to. Take special note of the folder name and location and proceed to the "Compiling in Eclipse" or the "Compiling with Maven" sections, depending on which you prefer. (This section assumes you have either Eclipse for Java or the Maven Build Automation 3.2.1 or better installed and functioning with the Java SDK. If you have neither, you should Google how to get one of them installed and working.)

[Back to Top](#Top)

### <a name="EclipseCompile"></a>Compiling in Eclipse
In this section I will explain how to import this project into Eclipse using two popular Plugins that simplify the import process. It is of course possible to add it in as a new project and configure the Build Paths, etc. manually. If you already know how to do that, then this section is not for you.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/eclipseimport_zpsc036059c.png)
<a name="M2EImport"></a>**Importing the Project using the M2E (Maven to Eclipse) Plugin**

This is by far the easiest way to import any maven project into Eclipse hands-free. If you have Eclipse but don't already have the M2E plugin, it can be found here : [M2E Plugin](https://www.eclipse.org/m2e/download/). If you don't know how to install plugins into Eclipse you can Google how to do it. In the image above you can see how to import ANY project into eclipse.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/exmavenproject_zpsbb13c39e.png)

Once you choose import, you will get a menu like this picture, and if you have the M2E plugin installed, you will see the sub-menu "Maven". From in the sub-menu, choose "Existing Maven Projects".

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/m2eselect_zps70415a25.png)

On the next screen, hit browse and point Eclipse to the location of where Github stores it's PaperMail Repository or where you unzipped the PaperMail source to and click "Ok".

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/m2eselect2_zps459009ba.png)

You should now see a window that looks like this. Go ahead and click "Finish" at the bottom of the window. You have now imported PaperMail using the M2E plugin! (All dependencies will be automatically provided by the M2E plugin!)

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/09997111-bfd7-436d-a2c2-b94cfabfb1b8_zpsad3dee14.png)

[Back to Top](#Top)

<a name="EgitImport"></a>**Importing the Project using the Egit/Github Plugin in Eclipse**

If you have Eclipse but don't already have the Egit plugin, it can be found here : [Egit Plugin](http://www.eclipse.org/egit/download/). If you don't know how to install plugins into Eclipse you can Google how to do it. In the image at the top of this section you can see how to import ANY project into eclipse. Using this method is a bit more complicated than the M2E method, as you still might have to manually download the dependencies and add them to the build path.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/gitclipse_zpsfc3ae1f8.png)

Once you choose import, you will get a menu like this picture, and if you have the Egit/Github plugin installed, you will see the sub-menu "Git". From in the sub-menu, choose "Projects from Git".

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/cloneuri_zps15cb3273.png)

On the next screen, click "Clone URI" and click the "Next" button at the bottom.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/cloneuri2_zpsc611053f.png)

In the URI section with the cursor in it, copy the URI from the PaperMail Github page shown below and paste it.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/gituri_zps4b144a09.png)

It should looks like this : 

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/gituri2_zps824b64f8.png)

If it does, go ahead and click "Next" at the bottom.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/masterpaper_zps63b14b10.png)

Make sure Master is selected and click "Next".

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/egit_zps1b052b57.png)

If you want, pick where you want Egit/Github to save PaperMail for working on in Eclipse. Otherwise, the default location is fine, just remember where it is.

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/egit2_zpse617f26a.png)

Almost done! Click "Import as General Project."

![](http://i940.photobucket.com/albums/ad241/Drkmatr1984/Egit3_zpsfe89bef0.png)

Finally! Lastly, name your project or leave it the default "Papermail", then click finish! PaperMail is now imported into Eclipse! (You may still have to configure your build path and dependency paths. M2E will do this for you automatically, but Egit and Eclipse in general will make you do this for every new project you import/create.

[Back to Top](#Top)

### <a name="CompileMaven"></a>Compiling with Maven

[Back to Top](#Top)

### <a name="Attention"></a>ATTENTION!

I REALLY NEED BUG TESTERS! IF INTERESTED PLEASE PM ME!I I WILL GIVE YOU CREDIT ON THE PLUGIN PAGE AND PLUGIN ITSELF FOR YOUR HELP! (This plugin is provided donation free. It takes a lot of time to code a plugin and testing for all possible scenarios is not easy for me :/ To Eliminate time with releasing stable copies of updated PaperMail versions with new features, bug testing helps alot, plus you/your server will have access to early releases of the plugin before they are hosted on bukkit.)

[Back to Top](#Top)