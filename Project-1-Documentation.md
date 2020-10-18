# Setting up the Antsle Appliance
Once the Antsle appliance is physically in your hands, setting it up isn't too complicated.  Aside from the trouble I had in getting the root password for the Antlse appliance that I had, which I was able to get through the awesome Antsle support team, it didn't take long for me to get into antMan.  There's only a few steps needed to set it up, which I've outlined below:
  
1. Plug in the power to the wall and then into the Antsle appliance.
2. If looking at the Antsle appliance from the back with the power on the right hand side, plug in an Ethernet cable to the lower left Ethernet jack and connect it to the router
3. Power on the Antsle, wait a few minutes, and then navigate to **myantsle.local**.  If you can't reach it that way, add :3000 to the end of the URL
4. Login as the default root user, which will allow you to begin setting up antHill
5. Once you're inside antHill, you'll need the serial number (which should be on the bottom of the unit) and the root password
6. Follow the rest of the onboarding process and wait a few minutes for antMan to restart, login again, and you should see the antMan dashboard

# Creating Antlets
![image](https://user-images.githubusercontent.com/47866734/96385180-380f6e00-1160-11eb-9e10-2c1dd8954078.png)

Creating your first Antlet is super simple, and I was very surprised by that personally.  Creating a new Antlet is as simple as pressing the green **New antlet** button and selecting a few options, including Name, IP address, how much RAM and virtual CPUs you want to give the Antlet, as well as what template you want to use.  Templates can be compared to ISOs used in more traditional virtual environments such as VMWare.  Templates allow the user to choose what type of Antlet that they want to make.  For this first project, I made one Antlet that was running CentOS 7 and another that was running Windows 10.

![image](https://user-images.githubusercontent.com/47866734/96385212-6ee58400-1160-11eb-8172-c646606af7d8.png)

By default, Antsle gives you three templates that you don't have to download, with several more that you are able to download directly from Antsle as long as your appliance is connected to your network.  The three already on the appliance for me were CentOS-7 - KVM, FreeBSD - KVM, and debian - LXC.  I downloaded the templates for Ubuntu 18.04 and Windows 10.  You also have the option to import a KVM or QEMU image of your own to use in your environment, which is an option that I appreciate.

![image](https://user-images.githubusercontent.com/47866734/96385156-13b39180-1160-11eb-9525-b1231972bb91.png)

Once your Antlet is created, you can open up the console on the left hand side of your Antlet list as shown above, and this can be done for any of the Antlets that you create.  Above the list of Antlets is a live usage of CPU, which in the Antsle appliance I am using is a 4 core.  I mistakenly believed earlier that this was actually RAM usage, but it is actually CPU, which makes more sense as there is 16 GB of RAM in the appliance.  Once the Antlet has been created and you launch the console, you can use it just like you would a VM in a more traditional vSphere or VMWare virtual environment.