# Upgrading software on the Antsle Appliance
After receiving the Antsle appliance, it is possible that the software on it is not up to date with the most recent version.  The antMan (0.9.3) and edgeLinux (0.5.0) that came shipped with the Antsle appliance that I'm using has a known issue that doesn't allow upgrades to software from within the GUI.  As a result, I had to SSH into the Antsle console as root.  Here are the steps I did to upgrade the antMan software on the Antsle appliance:
* Once logged in to the console, navigate to the /usr/local/bin directory
* Run the script upgrade-antMan

The upgrade-antMan script will take a couple of minutes to run, and during this time, you will not have access to your Antlets or to the Antsle's web interface.  Once access to the interface has been restored, login as the root user and you'll be able to see the newly upgraded antMan GUI, which provides far more functionality than the previous version of antMan that was on the appliance.

<img width="942" alt="antMan New GUI" src="https://user-images.githubusercontent.com/47866734/99587611-4ea32200-29b7-11eb-8d02-06ffefacac9d.PNG">

The new antMan GUI shown in the screenshot above provides far more options and usability than the previous version of antMan that I was using in Design Project 1.  The menus have been redesigned and beautified compared to the previous more utilitarian design of the older GUI menus.  In addition, the new version of antMan provides the ability to view RAM usage, which was not available in the previous version of antMan that I had access to.  One interesting thing to note is that there doesn't appear to be a way to upgrade the software on the appliance from within the GUI.  It is possible that this feature is disabled as I am on the most recent version of the antMan GUI.

One method that was presented to upgrade the operating system (edgeLinux) on the Antsle appliance was to do a step-upgrade of sorts.  Instead of just upgrading to the most recent version of edgeLinux, according to a post on the Antsle forums, it was necessary to upgrade to version 0.12.0 before upgrading to the most recent version.  When I attempted to do this in the same directory that I was able to upgrade antMan, I was unable to do so as it appears to require a fresh install of the OS.  After weighing my options, I have elected to postpone the installation of the newest version of edgeLinux until at least the end of the semester.  This is because of the potential risk that it could wipe away all of the Antlets that I have made thus far.  In addition, when I attempted something similar previously when I did not have the root password for the appliance, the appliance that I have refused to connect to a display.  It wasn't an easy decision to make, but I will attempt to upgrade the OS when I have more time to deal with potential issues that may arise from the operation.

# Registering Antsle with antHill
Prior to upgrading the antMan software, the Antsle appliance was unable to connect to antMan, a service provided by Antsle, that among other things, allows a user to reset the root password for their Antsle appliance if they lose it.  This service is optional, and all communication between the Antsle appliance and antHill (therefore Antsle as well) can be stopped by stopping the antHilld service on the appliance.  In order to register the Antsle appliance, you will need to go to anthill.antsle.com, login with your Antsle account, and provide Antsle with the root password and serial number of your Antsle appliance to register it.  Once registered, you will have the option to change the root password of your appliance, as well as purchase an optional subscription (which I did not do).

<img width="856" alt="antHill" src="https://user-images.githubusercontent.com/47866734/99587337-f66c2000-29b6-11eb-888d-fd9c19a4ac91.PNG">

The above screenshot shows what antHill looks like when a server has been enrolled in the service.  The blacked out portion is the serial number, which I have obscured for privacy reasons.  Once a server has been enrolled in antHill, you are able to reset the password for the appliance itself, reconfigure the appliance, and unenroll the server in the antHill service.

# Testing the Limits of the Antsle Appliance
One of the main goals of Design Project 2 is to determine the limits of this particular Antsle appliance, which is equipped with a quad core CPU, 16 GB of RAM, and 2x 500 GB SSDs.  At the end of the first design project, I had created four Antlets in total, two CentOS Antlets and two Windows 10 Desktop Antlets.  To start this portion of Design Project 2, I elected to attempt to double the amount of Antlets and install Apache on each of the CentOS Antlets to simulate each student having a web server.  Having six Antlets up and with two of them installing the HTTPD package simultaneously, CPU was momentarily pinged at 99%, before falling down to a steady level between 84% and 90%.  RAM usage hovered between 10 GB and 10.4 GB used out of 16 GB available.  With 8 Antlets active simultaneously, four being CentOS and the other four being Windows 10, CPU usage was constantly pinged to 99% and RAM usage hovered around 12 GB used out of 16.

<img width="403" alt="Usage" src="https://user-images.githubusercontent.com/47866734/99590461-5f559700-29bb-11eb-85a4-7cd61040232b.PNG">

When the above resource usage screenshot was taken, there were no applications or packages being installed.  This leads me to believe that with the Antsle appliance that I have been provided, eight separate Antlets appears to be a relatively hard limit in terms.  This number obviously is not ideal for a classroom environment, but in spite of the low amount of Antlets that can be hosted on this particular Antsle appliance, I will still be able to simulate classroom workflows, albeit on a smaller scale than what would be done in a real Champlain College class.

# Simulating a Classroom Environment
Another goal of Design Project 2 was to simulate a classroom environment.  Due to the limitations of the hardware outlined in the above section, I had to limit the amount of Antlets to be tested as a student environment.  I created four CentOS web server Antlets and four Windows 10 Desktop Antlets.  Below, I will detail exactly what I did to each of the Antlets, sectioned by OS.

CentOS
* Renamed the hostnames to match the Antlet names (CentOS-1 - CentOS-4)
* Created one new sudo user on each Antlet (student1 - student4)
* Installed openssh to allow students to SSH into them from Windows
* Installed httpd to allow the creation of web server
* Created test index page in /var/www/html
* Installed tree as a stress test for hardware testing prior to cloning
* Installed nano as my preferred text editor

Windows
* Installed Wireshark as a stress test for hardware testing prior to cloning
* Created one new user on each Antlet (student1 - student4)
* Installed PuTTY to act as an SSH client for students
* Ensured I could navigate to each of the test web pages