# Upgrading software on the Antsle Appliance
After receiving the Antsle appliance, it is possible that the software on it is not up to date with the most recent version.  The antMan (0.9.3) and edgeLinux (0.5.0) that came shipped with the Antsle appliance that I'm using has a known issue that doesn't allow upgrades to software from within the GUI.  As a result, I had to SSH into the Antsle console as root.  Here are the steps I did to upgrade the antMan software on the Antsle appliance:
* Once logged in to the console, navigate to the /usr/local/bin directory
* Run the script upgrade-antMan

The upgrade-antMan script will take a couple of minutes to run, and during this time, you will not have access to your Antlets or to the Antsle's web interface.  Once access to the interface has been restored, login as the root user and you'll be able to see the newly upgraded antMan GUI, which provides far more functionality than the previous version of antMan that was on the appliance.