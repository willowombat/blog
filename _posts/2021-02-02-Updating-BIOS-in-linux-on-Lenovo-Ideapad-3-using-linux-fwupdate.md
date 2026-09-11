---
layout: post
title:  "Updating BIOS in linux on Lenovo ideapad 3 using fwupdate"
date:   2021-02-02 15:48:44 -0800
categories: Linux
tags: technology linux life
---
This post contains the instructions for updating the BIOS on a Lenovo ideapad 3 using only Linux and the tool 'fwupdate' which is available in Ubuntu, Fedora/RHEL and Debian.
I had quite a difficult time finding an image source but after weeks of trying I finally found this page...<a href="https://support.lenovo.com/pa/en/downloads/ds540232 ">https://support.lenovo.com/pa/en/downloads/ds540232 </a>that has the files 
needed for the linux utility. This page will let you search for your Lenovo product by serial number and then show the available BIOS update files for Windows and Linux. <br>
<img src="{{ site.baseurl }}/images/bio-page.png" width="50%" height="50%" alt=""><br>
Under Lenovo's system the BIOS updates come in .cap or capsule files that are contained in a zipped folder, you will need this file and the firmware.bin file as well as your system GUID to make this work.
If you have not installed fwupdate then please do, usually on Ubuntu it is <br>
<pre>apt install fwupdate</pre><br>
 or on Fedora/RHEL <br>
 <pre>dnf install fwupdate</pre><br clear="all">
 If you need your system serial number you can find it with the command...
<pre>sudo dmidecode -t system</pre><br><br>
To find your system GUID you will need to run the command:
<pre>fwupdate -l</pre><br>
<img src="{{ site.baseurl }}/images/fwupdate-command.png" width="50%" height="50%" alt=""><br clear="all">
it will give you back some long hex ID numbers (if your system is supported) and you will need this GUID to execute the command. Associated with each page of BIOS update files is a readme file at the
bottom, be sure to read it. <br>
I downloaded the bios update file and extracted it,<br>
<img src="{{ site.baseurl }}/images/bios.png" width="50%" height="50%" alt=""><br>
For my system it says the BIOS update file I need is N2HET60W file, so I open a terminal and navigate to that folder with that BIOS update ID which contains a file named firmware.bin and an XML file with info. Once in that
directory and having obtained the GUID I needed I can execute the command:
<pre>fwupdate -a GUID firmware.bin</pre><br>
If it is successful then you won't get any errors and the fwupdate command will simply finish and return the bash prompt to you. And Voila! you have updated your BIOS in Linux for a Lenovo machine. 

 
