# Sprint 4 - Pandemic Applications

The fourth and final sprint of the semester is a bit different from the previous three sprints of the Spring 2021 semester because it doesn't focus on a specific course to implement in a virtual environment.  Rather, this sprint focuses on something that I refer to as "Pandemic Applications", which is what I use to refer to remote connection methods to the Antsle appliance.

As a direct result of the ongoing COVID-19 pandemic, millions of students around the world have gone through a rapid transition to remote instruction rather than working in the classroom.  This means that on-campus labs and other resources that students relied upon to complete work are not accessible with the same degree of regularity or ease of use that they were prior to the pandemic.  Currently, the only method of accessing Antlets that I've showcased is first go to the myantsle.local antMan web GUI and open a console directly from there.  For this sprint, we are not going to be accessing Antlets via that method because that's not how students would be accessing Antlets in a classroom environment.

This is because the antMan web GUI shouldn't be accessed by students due to the ability to create and delete Antlets at will.  For this sprint, we will be implementing two methods to connect to Antlets from inside the LAN that the Antsle appliance exists on, as well as two methods to access Antlets from outside the LAN that the Antsle appliance exists on.  From within the LAN, we will be discussing how to create port forwarding rules for Linux Antlets as well as how to create a virtual NIC to give Antlets an IP address on your local network, in addition to the IP address on the local Antsle subnet.

# Access Antlets Using antMan
The traditional way that I have been accessing Antlets throughout the entire Capstone project thus far has been utilizing the antMan GUI.  antMan is the GUI front-end of the Antsle appliance, which shows system utilization, IP address, and the Antlets that you've created.  The below screenshot showcases what the antMan GUI's homepage looks like.

<img width="942" alt="antMan New GUI" src="https://user-images.githubusercontent.com/47866734/99587611-4ea32200-29b7-11eb-8d02-06ffefacac9d.PNG">

You can access the Antlets by clicking the **Console** button to the right of the Antlet name, which will provide a separate web window for you to access your Antlets, with the port being used starting at 6900, and then incrementing by 1 for each additional Antlet selected.

![image](https://user-images.githubusercontent.com/47866734/96386007-a9055480-1165-11eb-8fb2-069ec67b2efb.png)

# Accessing Antlets Not Using antMan on LAN

## Port Forwarding
The start of this final sprint is to ensure that we are able to access Antlets without needing to go to the antMan GUI first.  In order to set this up, some work will need to be done within the antMan GUI itself by whoever is the administrator of the Antsle appliance.  The first method that we will discuss is port forwarding Antlets.  By default, the Antsle appliance creates port forwarding rules for Antlets, while also providing the option to create your own port forwarding rules.  Antsle creates port forwarding rules to forward the ports for SSH (22) and RDP (3389) for several Antlets, although you may need to create new rules for yourself.  The screenshot below showcases the Port Forwarding tab of antMan, which can be accessed from the home page by selecting **Port Forwarding** on the left hand side.

![image](https://user-images.githubusercontent.com/47866734/115605535-a3bdc980-a2b0-11eb-95f8-a37dfadbf877.png)

By selecting the **Create** option in the upper right hand corner of the screen, you will be given the option to create a new port forwarding rule using the menu screen shown below.  For port forwarding, the destination port is the port you want to want to access and the source port is the port that you will be using to access the destination port.

![image](https://user-images.githubusercontent.com/47866734/115605596-b46e3f80-a2b0-11eb-8200-5e4b9e08b1c0.png)

Once the new rule has been created and enabled, you can test it out.  In the below screenshot, I used the port forwarded port of 22020 to access the Antlet known as HA-1 using SSH, which uses port 22 by default.

![image](https://user-images.githubusercontent.com/47866734/115606015-30688780-a2b1-11eb-88a0-5ad81f4ddfa0.png)

## Virtual NIC
I wasn't able to get the port forwarding rules working for port 3389.  After investigating and attempting to fix the issue, I stumbled across another method of remote access on the same LAN for accessing Antlets, both Linux and Windows Linux.  This method was to create a virtual NIC on the Antlet, which would give the Antlet an IP address on my local LAN, meaning it could be pinged and accessed outside of the antMan GUI.  Setting this up for either Windows or Linux is fairly straightforward, and it only requires a few steps to configure within antMan itself, although Windows will require a few additional configuration steps.

To setup the virtual NIC, click on one of the Antlet names in the antMan GUI, which will bring you to the **General** tab of the Antlet settings.  Once there, select the **Virtual Network** tab, where you should see a screen like the one in the below screenshot.

![image](https://user-images.githubusercontent.com/47866734/115607559-1e87e400-a2b3-11eb-843b-2ce572121566.png)

By default, each Antlet only has one virtual NIC, but we can go ahead and create a second one by clicking the **+ Virtual NIC** button in the upper right hand corner.  The interface should be left as default (br0), but the Model will depend on whether you are using a Windows or Linux Antlet.  For Windows, the Model should be e1000, and for Linux, I used VirtIO.  Once the Virtual NIC has been created, the same page in antMan will show that the Antlet now has 2 Virtual NICs once the Antlet has been powered on.

![image](https://user-images.githubusercontent.com/47866734/115607885-8807f280-a2b3-11eb-83a0-5d8978e8c6a3.png)

Once this has been done, you are all set to be able to access a Linux Antlet with a Virtual NIC using SSH and a local IP address, as shown in the screenshot below.

![image](https://user-images.githubusercontent.com/47866734/115611121-b38cdc00-a2b7-11eb-8176-5cc49bbeb5ff.png)

### Some Extra Steps for Windows
Now it comes to Windows, which requires a couple of additional steps to ensure that RDP is allowed for your user(s).  To do this, you first need to login to the Windows Antlet that you want to allow RDP into.  Once there, open up the Control Panel and go to System and Security > System.  Once there, select on the **Remote settings** option highlighted in the below screenshot.

![image](https://user-images.githubusercontent.com/47866734/115611961-bfc56900-a2b8-11eb-8b39-94ef8360cad0.png)

Once there, you should see the screen showed in the below screenshot.

![image](https://user-images.githubusercontent.com/47866734/115612064-da97dd80-a2b8-11eb-9b7d-433afda1ec87.png)

To allow RDP, change the settings so it resembles the above screenshot and click the **Select Users...** button.  This will bring you to the below screen, where you can press the **Add...** button to add a user to the RDP Users group in a similar way you would add a user to an AD group.

![image](https://user-images.githubusercontent.com/47866734/115612213-031fd780-a2b9-11eb-9fce-222c700f467a.png)

Once that has been configured, you should be all set to RDP into the Windows Antlet using its new local IP address as shown below.

![image](https://user-images.githubusercontent.com/47866734/115612312-1d59b580-a2b9-11eb-8f5c-9bdaa2c80a43.png)


# Accessing Antlets from Outside of the LAN

Now that we have established the ability to connect to Antlets from within the LAN without the prerequisite of first going to antMan, the next evolution of that concept is to find ways to connect to Antlets without being on the LAN at all.  For example, in Dublin, Champlain's campus building is nearly a half an hour walk away from where students live, and the majority of time in Dublin is not spent at the student center.  Because of this, it's necessary to be able to access everything you need from your dorm, even if it's Internet speed is not nearly as good as the one in Burlington.  There are two solutions that I researched and implemented in order to facilitate this for the final sprint.

## TeamViewer

The first solution that I researched and implemented for this sprint was to use TeamViewer to access the Antlet remotely.  TeamViewer is a remote access and remote control software that allows people to remotely access computers, often to perform technical support. TeamViewer does have a commercial version, but there is also a free version for personal use, which I took advantage of for this sprint.  TeamViewer has clients for a number of different desktop and mobile operating systems.  I installed TeamViewer on the Windows 10 Antlet called W10-1, as well as my laptop.  For this project, I am using W10-1 as a sort of jumpbox, which I can use to remote into other machines in the Antsle appliance that can't be accessed from the outside.

TeamViewer can be downloaded from the link provided **[HERE](https://www.teamviewer.com/en-us/products/teamviewer/)**, and for the purposes of this project, I'm using the free non-commercial version.

Once TeamViewer is installed on both your Antlet and the computer you are going to connect to the Antlet with (in my case I'm using my MacBook Pro), you can connect.  If you don't have a TeamViewer account, you can open the application on your Antlet and go to the **Remote Control** tab.  In that tab, you will see an ID and password like the below screenshot.

![image](https://user-images.githubusercontent.com/47866734/115889559-0b475680-a422-11eb-97e6-13e52b001956.png)

To connect to the Antlet, enter the Antlet's ID in the **Partner ID** field, where you should be prompted to enter the Antlet's TeamViewer password.  Once that's been entered correctly, you should be connected to the Antlet via TeamViewer, which will show a TeamViewer dashboard in the lower right hand corner of the screen.

**Perspective from Device TeamViewered Into:**

![image](https://user-images.githubusercontent.com/47866734/115924696-14e6b380-a44e-11eb-8ad1-0349c6b49c2a.png)

**Perspective from Device TeamViewered From: (The screen was cleaned after this, don't worry!)**
![image](https://user-images.githubusercontent.com/47866734/115925429-1b295f80-a44f-11eb-994c-e39ceb24b603.png)

## SoftEther VPN

The second method that we will be using to connect to the Antsle appliance from outside it's local LAN is a SoftEther VPN solution.  [SoftEther VPN](https://www.softether.org/) is an open-source free VPN program that was created as an academic project from the University of Tsukuba in Tsukuba, Ibaraki, Japan.  SoftEther works for Windows, Linux, mac, Android, iOS, and even Windows Mobile (for the few people who own a Windows Mobile device).  SoftEther relies upon having a host "server" (in my case it's my desktop PC) and a "client" (which is my MacBook Pro).  This will walk through the process of installing SoftEther VPN from both the client and server perspective, beginning with the server perspective below.

### Downloading SoftEther VPN
Downloading SoftEther VPN is fairly straightforward.  All you need to do to install it is go to https://www.softether.org, click **Download** in the left hand sidebar, and then select the first **Download SoftEther VPN** link for the primary download server hosted by Azure.

![image](https://user-images.githubusercontent.com/47866734/115972101-770cea80-a51a-11eb-9d35-4807a7377acf.png)

Once that link has been clicked on, you'll be brought to the SoftEther Download Center.  You'll have to select an option from each of the four drop-down boxes.  The options for Windows you'll want are shown here:

![image](https://user-images.githubusercontent.com/47866734/115972196-e8e53400-a51a-11eb-9d56-25e817af822b.png)

For MacOS, we won't be installing the SoftEther VPN Client tiself, instead taking advantage of the existing L2TP connection options that are available in that OS, which will be gone over in detail after the Setting up the SoftEther VPN Server section.

### Setting up the SoftEther VPN Server

Once the file has been downloaded, you'll want to double click on the installer in your Downloads to run it.  Once open, click next and you'll be asked to select what software components to install.  The option we'll want here is the **SoftEther VPN Server**, as seen below.

![image](https://user-images.githubusercontent.com/47866734/115972269-57c28d00-a51b-11eb-89a4-c5a65fb2edea.png)

Once selected, agree to the EULA, proceed through the prompts, and then the SoftEther VPN Server will be installed.  Once installed, double click on the only entry that should be available (localhost).  You'll then need to change the admin password for the server configurator, which once completed, will show the below screen that has setup options.  For the purposes of this sprint, the option that I selected was Remote Access VPN Server as there is only one VPN server in my configuration.

![image](https://user-images.githubusercontent.com/47866734/115972366-e20af100-a51b-11eb-953a-3e2703ecd971.png)

Once that's done, you'll be asked to configure Dynamic DNS Function, which will show your Public IP as well as the assigned Dynamic DNS Hostname.  For privacy purposes, I won't show mine, but by default, it should be vpn followed by a string of random numbers.  After setting up the Dynamic DNS, you'll have to select whether you want to allow connections from iOS and MacOS devices via L2TP/IPSec connections, which I do for the purposes of this lab.

After that's done, you'll need to create at least one user, as well as select a Local Bridge between the virtual Ethernet on the VPN side and the physical Ethernet on the local side, as shown in the below screen.

![image](https://user-images.githubusercontent.com/47866734/115972521-de2b9e80-a51c-11eb-8770-67587659264c.png)

Once a new user has been created, you'll be able to see the Manage Users screen, as shown in the below screenshot.

![image](https://user-images.githubusercontent.com/47866734/115972536-f996a980-a51c-11eb-8300-8bc8d8e546dd.png)

After the user(s) have been created and the local bridge has been defined, the VPN server is operational, but a client has to be established first.

### Installing VPN Client

The original plan was to use my MacBook Pro to connect to the VPN server hosted on my Desktop PC.  That plan did not work as intended as despite entering in all of the correct settings and opening ports in the firewall, neither my iPad or MacBook were able to connect to the VPN.  To make sure I wasn't going crazy, I pulled out my old laptop out of the drawer and installed the SoftEther VPN client on that machine.  I was able to do that, and was able to connect to my VPN server hosted on my desktop PC.  I'm unsure what went wrong with getting things working on MacOS, but nevertheless, I was able to persevere and get things working on an old laptop.  I will now walk through the process of getting the SoftEther client installed on Windows.

We will be using the same download link as before, but different options in the drop down menus, the correct ones are listed below.

![image](https://user-images.githubusercontent.com/47866734/115973939-be997380-a526-11eb-956d-bc52ffecfe72.png)

Installing the SoftEther VPN client is similar to the process of installing the SoftEther VPN Server, you click the download link, and run through the installation wizard, saying yes to the EULA.  Once in the client application itself, you'll be asked to create a virtual adapter.  The default name is VPN, which I would suggest keeping as you have to call it VPN or VPN with a number after it.  Once the adapter has been created, you should be all ready to plug in the settings for your VPN connection.  Once the VPN connection settings have been inputted, right click on the VPN entry and select **Connect**.  If everything went as expected, then you should now be connected to your VPN server and are now able to access Antlets.

Once the client application has been installed, the GUI is pretty barebones, and looks like the below screenshot.

![image](https://user-images.githubusercontent.com/47866734/115976587-78034380-a53d-11eb-96fe-4a932c9d2c50.png)