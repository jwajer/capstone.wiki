# Sprint 2 - NET 330
The second sprint for the Spring 2021 semester was focused on determining whether NET 330, Network Design, can be run on the Antsle appliance.  In order to test this, I met with Adam Goldstein, the professor for the course at Champlain College to determine the technical requirements for the course. Through our discussion, Duane told me that students mainly use a Windows 10 based machine, but there are a few labs that use CentOS, and one that involved VyOS. I already had the CentOS Antlets and the Windows 10 Antlet, so I attempted to get VyOS working on the Antsle appliance.  After multiple attempts to upload the VyOS ISO, no Antletw as able to be successfully powered on using the ISO, giving an error every time I tried.  ANd from the information that I gathered on the Antsle forums, nobody has seemed to have attempted this operation either.

NET 330 was one of the courses that I had envisioned to test for this Capstone because of its relatively low resource overhead compared to other courses such as SYS 265 or SEC 350.  I took NET 330 in the Spring 2020 semester, in the middle of which education was forced into remote instruction due to the currently (as of writing this) ongoing COVID-19 pandemic.  The coursework was easy to replicate on my own computer as many of the labs only relied upon Windows and software installed on a Windows machine, such as Cisco Packet Tracer.

I still have access to the NET 330 shell from when I took the course, so I was able leverage that resource in order to replicate labs that students will complete in the course.  After reviewing the material, I decided to take three weeks worth of assignments for Packet Tracer along with the HAProxy Load Balancer Lab, and complete them within the Antsle virtual environment.  The HAProxy Load Balancer Lab was used in replacement of the VyOS lab that is used now, the reasons for which are gone over in some more detail in the Week 6 Reflection.  The documentation for this sprint will be more verbose than that of SYS 320 due to the necessity of going over Packet Tracer and Linux operations in a step by step format as it wouldn't be advisable to provide a Packet Tracer file with no context.

# Creating the Antlets
Antlet creation has been covered in previous documentation, but I thought it best to go over the topic again here to decrease the amount of page changing that is necessary in replicating my work for the SYS 320 course.  For my test of NET 330, I used one Windows 10 Antlet and three CentOS Linux Antlets.  The process to create Antlets is as follows:

1. Log into the Antsle appliance's antMan GUI
2. On the home page go to where it says **antlets** and click the green **+Create** button on the right hand side
![image](https://user-images.githubusercontent.com/47866734/108635352-0596ba00-744d-11eb-9d26-e9609c2e9400.png)
3. Name the Antlet and select the template (equivalent to ISO) that you want to use.  You can also change the amount of RAM and virtual CPU cores assigned here as well
![image](https://user-images.githubusercontent.com/47866734/108635407-3b3ba300-744d-11eb-819a-986e9ca384ac.png)
![image](https://user-images.githubusercontent.com/47866734/108635420-4bec1900-744d-11eb-9d76-43099569252a.png)
4. Once you're all set, click the green **Create antlet** button at the bottom and the Antlet will be made for you

**NOTE:** Ideally I would assignmore RAM and virtual CPU cores to the Windows Antlet specifically, but the Antsle appliance that has been provided to me only has 4 cores and 16 GB of RAM, limiting the amount of Antlets that can be run on the appliance significantly compared to what is desired for a class.

# Cisco Packet Tracer
Cisco Packet Tracer is a visual simulation tool made by Cisco that allows users to create virtual networks to imitate a network without needing the equipment to setup a network.  It simulates the configuration of Cisco routers and switches using a simulated command line interface, and allows users to create entire subnets and networks using the software.  The version of Packet Tracer used for this sprint was 7.2.1, which was provided as a part of the NET 330 course that I was enrolled in.  For this sprint, I chose 3 labs from different points of the semester that utilized Packet Tracer and re-created them in the Antsle environment.

## Packet Tracer Review Lab (Lab 1-2)
The first lab that I chose to test in the Antsle environment was the first lab that I completed in the course that required the use of Cisco Packet Tracer.  It only had one router, two switches, and two computers, so it wasn't nearly as complex as the labs later in the semester were.  I will walk through the process of completing the lab step by step below:
1. Open up Cisco Packet Tracer and create a new file
2. In the lower left-hand corner of the screen, there should be a series of 6 icons beneath the time spent in Packet Tracer.  Click on the first icon (image of router and switch) and drag 1 Cisco 1841 Router onto the workspace
3. In the bottom tray of icons, click the second icon (looks like a box) and drag 2 Cisco 2960-24 Switches onto the workspace
4. Click on the second icon (image of laptop and server) and drag 1 laptop and 1 server onto the workspace
5. Click on the lightning bolt icon and select the third cable from the left ("Straight Through") cables and connect the laptop and server to the switches, then the switches to the router.  I used FA 0/0 on the switches for the Router connection and then FA 0/1 on the switches for connections to the individual machines.  On the Router, FA 0/0 was for Foster and FA 0/1 was for Skiff.
6. Double click on the Router and go under Config, and then to Interface FA 0/0.  For 0/0, use 192.168.1.1 for IP and 255.255.255.0 for the subnet mask.
7. Repeat Step 6 for FA 0/1, but change the IP to 192.168.3.1
8. For the server and laptop, double click on them and under Config > Global > Settings, put the gateway address for the router in as the gateway
9. For the laptop, under Config > Interface > FA 0/0, put 192.168.1.2 for the IP and 255.255.255.0 for the subnet mask
10. For the server, under Config > Interface > FA 0/0, put 192.168.3.2 for the IP and 255.255.255.0 for the subnet mask
11. To re-name items in the workspace, double click on the existing name and type in the new name
12. To make sure everything is working correctly, double click on the laptop, go to Desktop > Command Prompt and ping the server.  The first ping request might fail, but the other three should succeed.  Try it again and all 4 ping requests should go through.

When finished with the above lab, the end result should resemble the below image.
![image](https://user-images.githubusercontent.com/47866734/111044042-35b1f700-8414-11eb-882f-fe82d562e3cd.png)

## Champlain Example NAT Lab (Lab 5-3) 
NAT, or Network Address Translation, is the method of remapping one IP address space into another IP address space by modifying information in the IP header of packets when in transit across a routing device.  This technique is commonly employed in homes and businesses using IPv4 to map the private IP addresses (10.x.x.x, 172.16.x.x, and 192.168.x.x) to a public IP address so that those devices can reach the greater Internet.  This lab's purpose is to take what was learned in the previous NAT configuration labs and apply them in a small mock-up of the Champlain and CNCS infrastructure.  We were given a base Packet Tracer file to start, so as most people don't have that file, I will detail what is needed below:
* 4 PCs
* 2 Servers
* 3 2960-24 Switches
* 3 2911 Routers
* 1 Switch-PT
* 2 2811 Routers
* 1 Server-PT
* The two 2811 Routers are connected by Cross-Through cabling, everything else uses Straight-Through Cabling

The layout of the lab workspace should resemble the below screenshot:
![image](https://user-images.githubusercontent.com/47866734/111051212-62b7d700-841f-11eb-95d6-5cdb7246cac2.png)

The IP address and subnet information for each device can be viewed below:
![image](https://user-images.githubusercontent.com/47866734/111051179-23898600-841f-11eb-8d2e-950b7bcc7349.png)

### Configuring PAT on the CC Border Router
After ensuring that all devices have IP addresses properly assigned, the first step in configuring NAT is to configure PAT for the CC Border Router.  PAT, or Port Address Translation, is an estension to NAT that allows multiple devices in a network to be mapped to a single IP address in order to conserve IP addresses.  Each device that uses the same IP address uses a different port, hence the port in Port Address Translation.  The steps to configure PAT are detailed below, and are all done in the CLI and in Router-Name(config)# mode unless otherwise stated:
1. Run the command **ip route 0.0.0.0 0.0.0.0 219.93.144.2** on the CC Border Router
2. Set the FA 0/0 as the inside interface by stepping into the interface in the CLI and running the command **ip nat inside**
3. Set the FA 0/1 as the inside interface by stepping into the interface in the CLI and running the command **ip nat outside**
4. Create an address pool called test for 192.168 clients by running the command **ip nat pool test 219.93.144.20 219.93.144.20 netmask 255.255.255.0**
5. Create an access list to tell the router who can use the IP pool by running the command **access-list 1 permit 192.168.7.0 0.0.0.255**
6. Repeat the last step, but this time for Foster by running the command **access-list 1 permit 192.168.3.0 0.0.0.255**
7. Run the command **ip nat inside source list 1 pool test overload**

After PAT has been setup properly, you should be able to go to the web browser of any of the lap PCs and browse to the Burlington Telecom Server's IP address.  As PAT has been setup, you will be able to view its contents.

### Configuring Static NAT on the Border Router
Static NAT is a bit more straightforward solution of NAT compared to PAT that we just implemented.  The goal of static NAT is to "masquerade", or disguise, a desired private IP address to a public IP address.  In our case, we want to allow the Pub Web Server, which has a private of IP of 192.168.7.3, to be reached from the 219.93.144.0 network via the Burlington Telecom Server.  The steps to configure static NAT are detailed below, and are all done in the CLI and in Router-Name(config)# mode unless otherwise stated:
1. Set the FA 0/0 as the inside interface by stepping into the interface in the CLI and running the command **ip nat inside**
2. Set the FA 0/1 as the outside interface by stepping into the interface in the CLI and running the command **ip nat outside**
3. Create the static NAT rule by running the command **ip nat inside source static 192.168.7.3 219.93.144.50**

To make sure that the static NAT route has been set properly, go to the Burlington telecom server, open the web browser, and navigate to http://219.93.144.50.  If you see a webpage, then you're all set.

## OSPF with Authentication Lab
OSPF, or Often Shortest Path First, is a routing protocol for IP networks that uses a link state routing protocol to distribute routing information within a single autonomous system.  OSPF uses an algorithm to determine the shortest path to all known destinations, which is calculated by using the metric of cost.  By default, OSPF isn't secured with any form of authentication, as without it, a bad actor could create false routing tables into an environment with the potential to cause a DoS attack.

OSPF authentication is configured on the router-level to provide a passcode to authenticate OSPF messages.  This is commonly done with either a standard plaintext password or a password that is supplied with MD5 hashing to ensure that the passwords don’t go across the network plaintext.  By default, routers that are using OSPF have null authentication, which means that there is no authentication for OSPF.  Authentication is not required, but if authentication is used, it is necessary for all routers on a network segment to have the same password and authentication method to ensure they can communicate with OSPF.  In order to configure OSPF authentication, an OSPF authentication key needs to be set up on each interface that utilizes OSPF.  Once authentication is configured on a router’s interface, it needs to be turned on.

### Network Setup
Before starting with configuring OSPF, the actual network needs to be configured in Packet Tracer.  To complete this lab, you will need to drag the following into your Packet Tracer workspace:
* 4 2911 Routers
* 2 2960-24TT Switches
* 2 PCs
* The routers are connected with Cross-Through cabling, everything else uses Straight-Through cabling

Once everything has been dragged into the workspace, IP addresses will need to be configured.  The below image shows the IP information for each device on the network:
![image](https://user-images.githubusercontent.com/47866734/111074440-53856780-84b9-11eb-9656-db71bae88215.png)

Once everything has been configured in Packet Tracer and all devices have an IP address, your workspace should resemble the below image:
![image](https://user-images.githubusercontent.com/47866734/111074435-49636900-84b9-11eb-8cba-b5d2003466af.png)

### Configuring OSPF
Configuring OSPF on Cisco routers in Packet Tracer is a two step process, but these steps need to be re-done for each router you have in your environment.  I will walk through router-by-router exactly what needs to be typed to configure OSPF properly.  One thing to note is that the commands use the wildcard mask, which is the inverse of the standard subnet mask.  That means that if your subnet mask for a given network is 255.255.255.0, the wildcard mask will be 0.0.0.255.  All commands will start in config mode unless otherwise stated:

**Border Router**
* router ospf 1
* network 10.20.1.0 0.0.0.7 area 0

**East Router**
* router ospf 1
* network 10.20.1.20 0.0.0.3 area 0
* network 10.20.20.0 0.0.0.255 area 0

**West Router**
* router ospf 1
* network 10.20.1.32 0.0.0.3 area 0
* network 10.20.40.0 0.0.0.255 area 0

**Data Center Router**
* rotuer ospf 1
* network 10.20.1.0 0.0.0.7 area 0
* network 10.20.1.20 0.0.0.3 area 0
* network 10.20.1.32 0.0.0.3 area 0

After OSPF has been configured, it might take a minute or two for the configuration to be accepted.  Once it is, you should be able to ping the East PC from the West PC.

# HAProxy Load Balancer
HAProxy is a free and open-source software that allows for the creation of a high availability load balancer and proxy server for TCP and HTTP based applications that allows requests to be given to multiple backend servers reached through a single frontend server.  The way that we are going to use HAProxy is to load balance two web servers that were already built, specifically CentOS-1 and CentOS-2.  In order to test this functionality, we need to create a new CentOS Antlet to serve as the frontend for HAProxy, which I called HA-1.  Before getting started with the lab in earnest, there may be some prep work that will need to be done on the Antlets.  This prep work (if not done already) is detailed below and divided into two sections; one for all Antlets and the other for only CentOS-1 and CentOS-2:

**All Antlets:**
* yum update
* yum install nano
* yum install firewalld
* systemctl start firewalld
* systemctl enable firewalld
* systemctl status firewalld

**Only CentOS-1 and CentOS-2:**
* yum install httpd
* firewall-cmd --permanent --add-port=80/tcp
* firewall-cmd --reload
* Create a text file called index.html in the /var/www/html directory on CentOS-1 and CentOS-2 that tells the user what server it is
* systemctl start httpd
* systemctl status httpd
* Make sure you can browse to both of the server IP addresses from the Windows Antlet

Once the prep work has been completed, we can now move onto the bulk of the lab: configuring load balancing with HAProxy.

## Configuring Load Balancing in HAProxy
In the version of the lab that I did, we were provided ISOs that had HAProxy already installed, but in Antsle, we have to install the HAProxy package, which can be done by running the command **yum install haproxy**.  Once HAProxy has been installed, the next step is to configure the load balancing for HAProxy in the haproxy.cfg file.  Just in case any mistakes are made, make a copy of the haproxy.cfg file with the following command:
* **cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak**

Once the backup of the config file has been made, edit the haproxy.cfg file and make the following changes in the #define frontend section:
* Rename the frontend variable value to **web-srv-pool-1** (Creates a VIP group for server pools called web-srv-pool-1)
* If not already done, change the bind to **bind *:80** (Server pool will use HAProxy IP with port 80)
* Change the default_backend variable to **web_servers** (Backend server group is web_servers)

After the frontend has been defined, now it's time to move to the #define backend section and make the following changes:
* Change the backend variable to **web_servers** (Reflects change to #define frontend)
* If not already done, change the balance variable value to **balance roundrobin** (Roundrobin method is load server 1, then 2, then 1, then 2)
* Remove the server lines and add the following two lines:
  * server CentOS-1 10.1.1.10:80
  * server CentOS-2 10.1.1.12:80

Save and exit the haproxy.cfg file and restart the haproxy service.  After restarting the service, check the status of haproxy to make sure it's active.  To test if everything's working right, go to the HAProxy IP address, for me it was 10.1.1.20, and reload it once or twice once there.  You should see it switching between CentOS-1 and CentOS-2 when you reload the webpage.  Now that HAProxy is working correctly, it's time to shore up it's logging and make some checks to ensure HAProxy knows when a server is offline.

## HAProxy Logging, Health Checks, and Other Configurations
Logging and health checks are an important way of ensuring that the setup that you just finished working on is working properly, and if it isn't, you'll know about it.  Logging on Linux, at least in our case, is done using the rsyslog service.  So, to make changes to how rsyslog operates, we'll need to edit the /etc/rsyslog.conf file.  Once there, make the following changes:
* Uncomment lines 15 (**$ModLoad imudp**) and 16 (**$UDPServerRun 514**)
* Right below those uncommented lines, add the line **$AllowedSender UDP, 127.0.0.1**
* Go to line 54 (Under the **RULES** section) and change the line to reflect the below example:
  * ***.info;mail.none;authpriv.none;cron.none,local2.none   /var/log/messages**
* Right below that, add another line that has the text **local2.'*' /var/log/haproxy.log** (not including the '' around the * after local2.)

Save and exit the rsyslog.conf file and then restart the rsyslog and HAProxy services.  After that, run the command **tail -f /var/log/haproxy.log** and go to the HAProxy frontend IP address.  If everything was done right, you should see connection information in the log file.

Now that logging has been configured, the next step in increasing the usability and functionality of our HAProxy setup is to configure health checks.  Overall, it's simpler to implement than rsyslog logging, but it's no less important.  Edit the haproxy.cfg file and under the backend section, you'll see the server lines that were added earlier.  At the end of each of those lines, write the word **check**, then save and exit the file.

To test this check feature, run the **tail -f /var/log/haproxy.log** command once again and shutdown one of the servers.  You might have to wait for a minute or two, but you should eventually see a "Server-Name is Down" message show up in the log.  If you go to the frontend IP address, you should only get responses from the server is up.  Now, turn back on the server that was shut off, and after a moment, you should see a "Server-Name is Up" message in the log.

The final thing we'll be doing is to change the listening port on CentOS-1 and CentOS-2 from its default port of 80 to a new port of 8008.  In many cases, backend servers don't use one of the standard ports, and so we will be changing that so users are encouraged to go to the frontend address rather than go to the backend addresses directly.  Go to the /etc/httpd/conf/httpd.conf file and change the listening ports from 80 to 8008.  Save and exit the file and then restart the httpd service.  Next, open up the firewall on the web servers to allow port 8008 traffic through.  Then, go to the HAProxy Antlet and change the server ports to 8008, but keep the frontend port as 80.  Save and exit the file, and to test this functionality, go back to the frontend address and if it's properly working, you should still be able to see the roundrobin working like it was before.
