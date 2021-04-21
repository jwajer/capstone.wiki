# Sprint 4 - Pandemic Applications

The fourth and final sprint of the semester is a bit different from the previous three sprints of the Spring 2021 semester because it doesn't focus on a specific course to implement in a virtual environment.  Rather, this sprint focuses on something that I refer to as "Pandemic Applications", which is what I use to refer to remote connection methods to the Antsle appliance.

As a direct result of the ongoing COVID-19 pandemic, millions of students around the world have gone through a rapid transition to remote instruction rather than working in the classroom.  This means that on-campus labs and other resources that students relied upon to complete work are not accessible with the same degree of regularity or ease of use that they were prior to the pandemic.  Currently, the only method of accessing Antlets that I've showcased is first go to the myantsle.local antMan web GUI and open a console directly from there.  For this sprint, we are not going to be accessing Antlets via that method because that's not how students would be accessing Antlets in a classroom environment.

This is because the antMan web GUI shouldn't be accessed by students due to the ability to create and delete Antlets at will.  For this sprint, we will be implementing two methods to connect to Antlets from inside the LAN that the Antsle appliance exists on, as well as two methods to access Antlets from outside the LAN that the Antsle appliance exists on.  From within the LAN, we will be discussing how to create port forwarding rules for Linux Antlets as well as how to create a virtual NIC to give Antlets an IP address on your local network, in addition to the IP address on the local Antsle subnet.

# Accessing Antlets

## Access Antlets using antMan
The traditional way that I have been accessing Antlets throughout the entire Capstone project thus far has been utilizing the antMan GUI.  antMan is the GUI front-end of the Antsle appliance, which shows system utilization, IP address, and the Antlets that you've created.  The below screenshot showcases what the antMan GUI's homepage looks like.

<img width="942" alt="antMan New GUI" src="https://user-images.githubusercontent.com/47866734/99587611-4ea32200-29b7-11eb-8d02-06ffefacac9d.PNG">

You can access the Antlets by clicking the **Console** button to the right of the Antlet name, which will provide a separate web window for you to access your Antlets, with the port being used starting at 6900, and then incrementing by 1 for each additional Antlet selected.

![image](https://user-images.githubusercontent.com/47866734/96386007-a9055480-1165-11eb-8fb2-069ec67b2efb.png)