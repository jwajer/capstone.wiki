# Upgrading software on the Antsle Appliance
After receiving the Antsle appliance, it is possible that the software on it is not up to date with the most recent version.  The antMan (0.9.3) and edgeLinux (0.5.0) that came shipped with the Antsle appliance that I'm using has a known issue that doesn't allow upgrades to software from within the GUI.  As a result, I had to SSH into the Antsle console as root.  Here are the steps I did to upgrade the antMan software on the Antsle appliance:
* Once logged in to the console, navigate to the /usr/local/bin directory
* Run the script upgrade-antMan

The upgrade-antMan script will take a couple of minutes to run, and during this time, you will not have access to your Antlets or to the Antsle's web interface.  Once access to the interface has been restored, login as the root user and you'll be able to see the newly upgraded antMan GUI, which provides far more functionality than the previous version of antMan that was on the appliance.

<img width="942" alt="antMan New GUI" src="https://user-images.githubusercontent.com/47866734/99587611-4ea32200-29b7-11eb-8d02-06ffefacac9d.PNG">

The new antMan GUI shown in the screenshot above provides far more options and usability than the previous version of antMan that I was using in Design Project 1.  The menus have been redesigned and beautified compared to the previous more utilitarian design of the older GUI menus.  In addition, the new version of antMan provides the ability to view RAM usage, which was not available in the previous version of antMan that I had access to.

# Registering Antsle with antHill
Prior to upgrading the antMan software, the Antsle appliance was unable to connect to antMan, a service provided by Antsle, that among other things, allows a user to reset the root password for their Antsle appliance if they lose it.  This service is optional, and all communication between the Antsle appliance and antHill (therefore Antsle as well) can be stopped by stopping the antHilld service on the appliance.  In order to register the Antsle appliance, you will need to go to anthill.antsle.com, login with your Antsle account, and provide Antsle with the root password and serial number of your Antsle appliance to register it.  Once registered, you will have the option to change the root password of your appliance, as well as purchase an optional subscription (which I did not do).

<img width="856" alt="antHill" src="https://user-images.githubusercontent.com/47866734/99587337-f66c2000-29b6-11eb-888d-fd9c19a4ac91.PNG">

The above screenshot shows what antHill looks like when a server has been enrolled in the service.  The blacked out portion is the serial number, which I have obscured for privacy reasons.  Once a server has been enrolled in antHill, you are able to reset the password for the appliance itself, reconfigure the appliance, and unenroll the server in the antHill service.

# Testing the Limits of the Antsle Appliance
One of the main goals of Design Project 2 is to determine the limits of this particular Antsle appliance, which is equipped with a quad core CPU, 16 GB of RAM, and 2x 500 GB SSDs.