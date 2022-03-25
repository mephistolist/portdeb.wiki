<!DOCTYPE html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"><meta charset="UTF-8">
<meta name="description" content="Portdeb - A ports-like system for Debian"><meta name="keywords" content="Portdeb, portdeb, Debian, Ports, Source Code"><meta name="author" content="Idi Amin Dada"><meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body><strong><h2><br>
<center>Introduction<br><br>

This section is for documenting information regarding common issues. Whenever possible, we will include detailed instructions for fixing an issue. However, certain circumstances may be outside our control and require contacting another vendor. We will document the vendor(s) in question where applicable. For now this section will serve as a mini wiki for Portdeb.
</div></h2>

<p><h2>Trouble-Shooting Common Issues</h2></p><pre><h3> 1.Source Repository Errors ...................................Updated 3/14/22 
 2.Dependency Errors ..........................................Updated 3/15/22 
 3.CFLAGS And Problematic Variables ...........................Updated 3/16/22 
 4.LD_PRELOAD .................................................Updated 3/16/22 
 5.CPU And Memory .............................................Updated 3/16/22 
 6.Reporting New Issues, Contact and Support ..................Updated 3/25/22
</pre></h3>

<h2>Source Repository Errors</h2>
<p>When getting started you may encounter an error that source repositories are not enabled:</p></strong>
$ sudo portdeb -a foo<br>
Reading package lists... Done<br>
E: You must put some 'deb-src' URIs in your sources.list<br>
Try 'apt search foo'<br><br>
</pre></p>

<p><strong>As the output suggests, lines starting with deb-src will need to be added to your repositories. If you have repos like the following:</strong></p>
	
$ sudo grep '^deb ' /etc/apt/sources.list<br>
deb http://deb.debian.org/debian/ sid main non-free contrib<br>
deb http://ftp.de.debian.org/debian sid main non-free contrib<br>

<h2><p><strong>You will just need to make new lines starting with deb-src:</strong></p></h2>

$ sudo grep '^deb-src' /etc/apt/sources.list<br>
deb-src http://deb.debian.org/debian/ sid main non-free contrib<br>
deb-src http://ftp.de.debian.org/debian sid main non-free contrib<br>

<h2>Dependency Errors</h2>

<p>There are different reasons that dependency issues can occur. We support and admire what Devuan Linux is doing. However, some of their source packages are occasionally still have a dependencies for systemd. Since Devuan blocks the installation of systemd, this will cause dependency failures. Since we do not have access to their source code, we would recommend reaching out to Devuan or the maintainer of the package in question.</p>

<p>It should go without saying, mixing repositories from different versions of Debian can cause dependency problems as well. Making a Frankenstein of repositories is famous for this issue. Consolidate to one distro if this is you and you experience problems.</p>

<p>Lastly, there may be some package sources from Debian that the developer may have linked correctly for the binary, but neglected to with the source. Usually the terminial output will tell you what is missing and you may install that particular package manually. If this is the case you may wish to contact the package maintainer about this. You may find their email using commands like the following:</p>

<h2>CFLAGS And Problematic Variables</h2>

<p>One of the beauties and downfalls of a source based system is the ability to set custom flags for how the source is to be built. This can have very positive or negative consequences depending on what is used. If you are not well versed in this we do not advise using this feature. If you experience issues, these are the environment variables we are referring to:</p>

<pre>DEB_BUILD_MAINT_OPTIONS
CFLAGS
CPPFLAGS
CXXFLAGS
LDFLAGS</pre>

<p>To check if these varibles have been set you may check them by echoing them to the terminal:</p><

<pre>$ echo $CFLAGS
-march=native -g -O2 -pipe -fpic -fPIE -D_FORTIFY_SOURCE=2 -s</pre>

<p>If you experience failures building an application you can clear these variables by overwriting with empty space like so:</p>

<pre>$ export CFLAGS=" "</pre>

<p>If you find that these flags are getting reset after rebooting, you will want to check /etc/profile and ~/.profile to see if they exist there. If so you may comment out an entries with these variables to prevent this from reoccuring. Or you use these files to keep compilier flags you wish to re-use. Again, if you having issues, we suggest disabling these first instead.</p>

<h2>LD_PRELOAD</h2>

<p>As the title suggests, using the LD_PRELOAD variable can be problematic. This can be set in the LD_PRELOAD environment variable or in /etc/ld.so.preload. If you are unfamilar, this can be used to ensure a library is loaded whenever a binary is compiled. If you are having problems building with portdeb, we suggest confirming LD_PRELOAD is not set. As LD_PRELOAD is often used by malware, it is a good idea to keep an eye on this location anyway.</p>

<h2>CPU and Memory</h2>

<p>Normally CPU and memory are never a problem with portdeb. However, with software that is very complex and requires more resources to be built, this can be an issue. So far we have only observed this when building Firefox or Chromium. You may increase the CPU or memory on your device or vm to resolve this. Or you may reach out to the package maintainer about this issue. It should go without saying, issues like this are out of our control.</p>

<h2>Reporting New Issues, Contact and Support</h2>
<p>Should you have a new issue concerning this software you may report it here on github or try our <a href="https://discord.gg/UkKuEPPMba">discord</a>.</p>