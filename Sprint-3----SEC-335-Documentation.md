# Sprint 3 - SEC 335
The third sprint of the semester was focused on determining whether SEC 335 - Ethical Hacking & Penetration Testing, can be run on the Antsle appliance.  In order to test this, I met with Adam Goldstein, one of the professors for the course at Champlain College, to determine what students need.  The main resource students need is a Kali VM to act as the threat actor, with various Windows and Linux targets being used at different points of the semester depending on the focus for that unit.

Out of the three courses that I tested for my Capstone, this was the course that I expected would give me the most trouble with the Antsle, and my thoughts were not unfounded.  The Kali template image on the Antsle appliance that I was supplied was based on Kali version 2016.1, which was created in 2016.  I was able to update this to 2021.1, but the GUI was not able to be upgraded without throwing errors.  In addition, uploading ISO files to the Antsle appliance weren't able to be successfully made into new Antlets, and this was sown over multiple different ISO files.

As a direct result of these findings, I had to pivot the method with which I tested the remote capability of the course.  The way that I tested the remote capabilities for this Capstone was to create a vSphere environment on my local desktop PC, which has an 8 Core 16 Thread CPU and 32 GB of RAM, significantly more than the Antsle appliance.  This means that I won't have to worry as much about the hardware constraints of the system that I'm using to run the course for testing.

I still have access to the SEC 335 Canvas shell from when I took the course, so I was able to leverage that resource in order to replicate labs that students will complete in the course.  After reviewing the material, I am taking a similar approach to NET 330 where I take three weeks worth of labs and replicate them on my virtual environment.  For SEC 335, I have taken one lab from each of the three stages of Ethical Hacking that we were taught in the course; Recon, Probe, and Exploit.  From there, I will provide detailed step by step documentation of the entire process from VM creation to doing the actual labs in the virtual environment.  From this standpoint, this documentation will be fairly similar in structure and length to the documentation of NET 330.

# Creating the Antlets
Antlet creation has been covered in previous documentation, but I thought it best to go over the topic again here to decrease the amount of page changing that is necessary in replicating my work for the SYS 320 course.  For SYS 320, each student needs one Windows 10 Antlet and one CentOS Linux Antlet.  The process to create Antlets is as follows:

1. Log into the Antsle appliance's antMan GUI
2. On the home page go to where it says **antlets** and click the green **+Create** button on the right hand side
![image](https://user-images.githubusercontent.com/47866734/108635352-0596ba00-744d-11eb-9d26-e9609c2e9400.png)
3. Name the Antlet and select the template (equivalent to ISO) that you want to use.  You can also change the amount of RAM and virtual CPU cores assigned here as well
![image](https://user-images.githubusercontent.com/47866734/108635407-3b3ba300-744d-11eb-819a-986e9ca384ac.png)
![image](https://user-images.githubusercontent.com/47866734/108635420-4bec1900-744d-11eb-9d76-43099569252a.png)
4. Once you're all set, click the green **Create antlet** button at the bottom and the Antlet will be made for you

**NOTE:** Ideally I would assignmore RAM and virtual CPU cores to the Windows Antlet specifically, but the Antsle appliance that has been provided to me only has 4 cores and 16 GB of RAM, limiting the amount of Antlets that can be run on the appliance significantly compared to what is desired for a class

# Creating VMs in VMWare Workstation 16 Player
The previous sprints have focused only on the Antsle appliance, and as such, there was previously no need to cover a different virtualization solution.  Due to the issues with Antsle and ISOs that I mentioned in my reflections, as well as earlier in this documentation, it was necessary to pivot to a different virtualization solution.  The solution that I'm using is VMWare Workstation 16 Pro, which offers a 30 day free trial, but is normally a paid solution.  There is a free VM software provided by VMWare called VMWare Workstation 16 Player, but that only allows one active VM window to be open at a time, which is not workable for our needs.  For this sprint, I downloaded the free trial of VMWare Workstation 16 Player, and from there created the VMs that I needed using the steps that are outlined below.

1. Once VMWare Workstation 16 Pro has been installed, you should see a screen that looks like this screenshot: ![image](https://user-images.githubusercontent.com/47866734/113460105-95813980-93e5-11eb-8968-d6f1737f039e.png)
2. Click the **Create a new Virtual Machine** option and select **Typical**
3. If you have an ISO like I do, on the Guest Operating System screen of the wizard, select the ISO option and find it in your file explorer.  Once done, you screen should look like this: 

![image](https://user-images.githubusercontent.com/47866734/113460195-d6794e00-93e5-11eb-8ad4-74ef0cacbca1.png)

3. You should be able to leave the Select a Guest OS screen as default
4. Name the virtual machine and select its location (I saved mine to an external drive to save space)
5. Select disk size and select whether you want your virtual disk to be one file or multiple (multiple is the default option)
6. Once done, you will be given a final option to review and then select **Finish**
7. After the VM has been created, power it on and proceed through the installation process for Kali Linux
8. Most options can be left as default, but leave the domain name field blank
9. Wait for the OS to install
10. Go to the Virtual Machine you created and select the **Power on this virtual machine** option
11. Once everything is all done, you'll be able to login to the OS, as shown in the below screenshot:
![image](https://user-images.githubusercontent.com/47866734/113460825-06c1ec00-93e8-11eb-83b6-86f166109a43.png)

# Opening a Previously Created VM File
There may be circumstances that arise where you are provided the virtual machine pre-configured and ready to go, but not yet in your VMWare environment.  How to start up these types of VMs is shown below:
1. Get the VM files onto a drive that you have full control of (I use an external drive for this)
2. Go to the Home screen of VMWare and select the middle option from the screenshot below, which is **Open a Virtual Machine** ![image](https://user-images.githubusercontent.com/47866734/113460105-95813980-93e5-11eb-8968-d6f1737f039e.png)
3. Navigate to the location of the VM files in your file explorer and double click on the VMWare virtual machine configuration file
4. You may have a screen that asks you to "take ownership" over the virtual machine.  If the machine is on a drive that you fully control, select **Take Ownership** 

![image](https://user-images.githubusercontent.com/47866734/113484369-f5272580-9475-11eb-94c2-5d67393cf870.png)

5. Power on the virtual machine and get ready to work

# Passive Recon Tools Lab (Lab 1-3)

Passive recon is the first step of a penetration test, and involves doing searches on an organization or individual in order to find information about them.  This includes both general information such as their headquarters or employees as well as more technical information including domains, IP information, and certificate details.

**NOTE:** Make sure that your Kali VM's network adapter is not set to host only so that it can crawl the Internet

This lab showcases the first step of a penetration test well by utilizing three different tools to show how recon can be performed: theharvester, Metagoofil, and Netcraft.  **[TheHarvester](https://tools.kali.org/information-gathering/theharvester)** is a Kali package used by penetration testers in the early part of the process in order to help determine the footprint of a client on the Internet.  Theharvester is able to gather emails, subdomains, hosts, employee names and information, along with other useful information.  **[Metagoofil](https://tools.kali.org/information-gathering/metagoofil)** is a Kali package that can be installed to extract metadata of public documents relating to a particular organization.  **[Netcraft](https://sitereport.netcraft.com/)** is a very handy site that allows you to see many details about websites from across the Internet.  This includes their Netblock owner, name server information, as well as the technologies that their site is running, both client side and server-side.

## theHarvester
The first step of this particular lab is to use theHarvester to gather information about a particular organization by gathering emails, subdomains, hosts, employee names, and other important information from public sources.  This tool is used in the early stages of a penetration test to understand the footprint and scope of the target on an Internet.

To see the different options that theHarvester provides, simply run the command theHarvester in Kali and you should see this screen: 

![image](https://user-images.githubusercontent.com/47866734/113488134-24e02880-948a-11eb-870c-34af184e8a85.png)

To test theHarvester, I ran a couple of different commands to crawl the Internet looking for information about my chosen domain, champlain.edu, a domain that I am familiar with as it's my college.  The first command I ran was **theHarvester -d champlain.edu -b linkedin**.  The -d switch is for domain and the -b switch is for where you want to search.

After a few seconds, theHarvester was able to pull 305 results of people from Champlain College on LinkedIn.  For privacy and to make sure this documentation isn't too long for its own good, I'm not going to list any names here, but I'll show the top of the output here: 

![image](https://user-images.githubusercontent.com/47866734/113488317-5279a180-948b-11eb-89cb-a13058ca2e4b.png)

The second theHarvester command that I ran was similar to the first, but the difference being I swapped out -b linkedin for -b google, making the whole command **theHarvester -d champlain.edu -b google**.  The output of that command (with personal information blacked out) is shown below, and shows that theHarvester was able to find 9 emails and 3 hosts:

![image](https://user-images.githubusercontent.com/47866734/113488410-f19e9900-948b-11eb-940b-4ad71c40fe38.png)

## Netcraft
The second step of this lab is to go to sitereport.netcraft.com to run a report on your chosen site or domain to see what it's running.  Unlike theHarvester or Metagoofil, there isn't a command that needs to be run, just type in the website and view the report that's provided.  Once the report has finished, the first section of the champlain.edu report looks like this: ![image](https://user-images.githubusercontent.com/47866734/113488557-e8fa9280-948c-11eb-9dc8-a539b6486730.png)

The full site report for champlain.edu can be viewed **[HERE](https://sitereport.netcraft.com/?url=https%3A%2F%2Fwww.champlain.edu)**

## Metagoofil
The final step of this lab is to use the Metagoofil command.  Metagoofil will need to be installed on the Kali VM, which can be done by running the command **sudo apt-get install metagoofil**.  Once installed, you can run the command **metagoofil -h** to bring up the help page, which shows you what each of the optional arguments can be used for.

The command that I ran to test Metagoofil on the champlain.edu domain was **metagoofil -d champlain.edu -t pdf,doc,ppt,sxlx,pptx,docx -n 10 -o metagoofil-save**.  The -d option is for domain, -t defines the file types to search for, -n is the number of files of each type to download, and -o is the directory of where to save the file.  One thing to note is that Google might block search attempts if you try to find too many files too quickly.  The top of the output can be seen below:

![image](https://user-images.githubusercontent.com/47866734/113488830-84d8ce00-948e-11eb-9494-3fcd70c7b781.png)

# Metasploit Class Labs (Labs 6-1 and 6-2)
[Metasploit](https://www.metasploit.com/) is an exploitation framework that is currently owned by Rapid7.  It is a widely used tool by penetration testers because of its versatility and usefulness.  Metasploit can be used during the exploit phase of a penetration test, but for the purposes of this lab and sprint, it is being used to facilitate the Probe and Exploit segments of a penetration test.  Probe, or also known as Vulnerability Scanning, which is the process of locating and identifying weaknesses in software and services of a particular target that can be exploited during the third and final phase of the penetration test.

## Metasploit - Setup and General Operations
At this point, you will need to change the network adapters of your VMs to be **Host-only**.  This can be done by right-clicking on the VM name under My Computer in VMWare Workstation, and select **Settings**.  Once there, go to Network Adapter, where you'll see a screen like the one below, from which select **Host-only**.

![image](https://user-images.githubusercontent.com/47866734/113489151-84d9cd80-9490-11eb-90a8-85949e945934.png)

Before actually running Metasploit, there are a few prerequisite steps that need to be done first, which are laid out below:
1. Open a terminal window and initialize the Postgres database by running the command **sudo systemctl start postgresql**
2. Initialize the msf database by running the command **sudo msfdb init**
3. To open up the Metasploit console, run the command **msfconsole**

Once the Metasploit console has been initialized, you will be greeted by some charming ASCII art as well as some basic information about Metasploit, including the version number and how many different modules there are to choose from.  It's recommended to setup a workspace to keep your work organized, which can be done by running the command **workspace -a WORKSPACE-NAME**.  I named my workspace sprint3 as this is the third sprint of my Capstone.  If you run the workspace command without any additional modifiers, it will tell you what workspace you're in, which can be seen in the screenshot below:

![image](https://user-images.githubusercontent.com/47866734/113490382-7c38c580-9497-11eb-90f7-76fce8ae6636.png)

After setting up the workspace, the first actual step to perform in Metasploit is to run a db_nmap scan to determine what services are running on the Target VM.  To do this, run the command **db_nmap -v -sV IP-HERE**, in my case the IP I used was 192.168.40.129.  The -v option prints out the version number of the service and -sV probes open ports to determine service and version information.  After a minute or two, the Nmap scan will have finished, and you are able to view the results.  The results of the db_nmap scan that I performed on the Target VM are shown below:

![image](https://user-images.githubusercontent.com/47866734/113490475-2b759c80-9498-11eb-81ed-caba12900383.png)

Confirming whether the scan's results have been saved to the Metasploit database can be done with two simple commands **hosts** and **services TARGET-IP**.  The results of those commands are shown below:

![image](https://user-images.githubusercontent.com/47866734/113490572-eef67080-9498-11eb-9361-3d6c1b4594b6.png)

## Metasploit - MySQL and SSH
Lab 6-1 covered using an auxiliary scanner provided by Metasploit to discover MySQL logins on the target VM.  Modules are what Metasploit uses to run exploits or scans on other systems.  The lab specifically requests an auxiliary module (as opposed to evasion, exploit, or post modules), and this will need to be searched for.  To search in Metasploit, the syntax is as follows: **search type:auxiliary mysql**, which displays 15 different modules that we can use:

![image](https://user-images.githubusercontent.com/47866734/113490689-b1461780-9499-11eb-81a3-04f576fd1e59.png)

The module that we're looking for is auxiliary/scanner/mysql/mysql_login, which can be selected either by typing **use 10** or **use auxiliary/scanner/mysql/mysql_login**.  Once the module has been loaded, running the command **show options** displays all of the different options you can set for the module.  Not all of them are mandatory, and Metasploit will tell you which settings are required.  To set an option's value, type in **set option_name setting**.  For example, if you wanted to set the RHOSTS (remote hosts) option to the address of your target VM, you would type **set RHOSTS 192.168.40.129**.  One other setting I change for this module is to **set USER_AS_PASS true** so that you can test root:root for a username and password combination.  You can run **show options** again to confirm that your setting were applied.  When you're ready to run the module, you can do so by either typing **exploit** or **run**.

Once the module has finished, it will tell you what it found, which in the case of my environment, the results are shown below:

![image](https://user-images.githubusercontent.com/47866734/113490907-164e3d00-949b-11eb-8b82-55f9f8558056.png)

Now that we have a login for the root MySQL admin account, it's time to test this to see what level of access we have.  To test this, open another terminal window aside from the Metasploit one and follow the process laid out below:
1. In the new terminal window, use the MySQL client to login to the Target VM by running **mysql -u root -p -h IP-HERE**
2. Run the query **show grants;** to see what the root user has access to (it's everything)
3. Load the /etc/passwd file and show it's output by running **SELECT LOAD_FILE('/etc/passwd') AS Result;**, which shows the /etc/passwd file

The final step of this lab is to create an SSH session from the Metasploit console to the Target VM.  To accomplish this task, a different auxiliary module will be needed than the one we used before.  Type in **search type:auxiliary ssh** and 24 results will appear.

![image](https://user-images.githubusercontent.com/47866734/113491356-1bf95200-949e-11eb-9cbf-3b79b7dd4b20.png)

The module that we're looking for is auxiliary/scanner/ssh/ssh_login, which can be selected either by typing **use 10** or **use auxiliary/scanner/ssh/ssh_login**.  Once the module has been loaded, running the command **show options** displays all of the different options you can set for the module.  Set the RHOSTS (remote hosts) option to the address of your target VM by typing **set RHOSTS 192.168.40.129** and type **set USER_AS_PASS true** so that you can test root:root for a username and password combination.  The final thing you'll need to add is a username, which I did by typing **set USERNAME msfadmin**.  Once that's done, check the options one last time before running the module.

Once the module has run, it will tell you if you were successful, but there's one last thing you need to do before being able to open an SSH session on the remote VM.  Run the **sessions** command in the Metasploit console and you'll see the different sessions open with remote machines.  By typing **sessions -i SESSION-NUMBER**, you'll go into that session.  In my case, the session ID was 1.  Now, you should finally be in an opened SSH session between the Kali VM and the target machine.  Below is a screenshot of what that session looks like:

![image](https://user-images.githubusercontent.com/47866734/113491507-354ece00-949f-11eb-91ce-5bf2b9d96599.png)

## Metasploit - Samba
Lab 6-2 covered using an auxiliary scanner provided by Metasploit to discover Samba exploits on the target VM.  Samba is a Windows interoperability suite for Linux and Unix that allows the integration of Linux/Unix servers and desktop into AD environments.  It's main purpose is to provide file and print services for Windows clients, but as mentioned earlier, can be run on Linux.  Samba runs on ports 139 and 445, which were two of the open ports found through the Nmap scan that was run earlier.  Set the RHOSTS value to your target VM's IP address and then run the module, which will provide output similar to the below screenshot:

![image](https://user-images.githubusercontent.com/47866734/113493257-c4fa7980-94ab-11eb-861b-9af5ce28a125.png)

In this instance, the target VM is running Samba version 3.0.20, which after doing some research it can be determined is a vulnerable version corresponding to CVE 2007-2447.  You can search for CVEs in Metasploit by typing in **search CVE:2007-2447**, which will only show one corresponding option, the usermap script shown below:

![image](https://user-images.githubusercontent.com/47866734/113493315-36d2c300-94ac-11eb-8b25-b5303398b1b8.png)

A few of the options need to be changed, mainly setting RHOSTS to your target VM, LHOST to your Kali's IP address rather than the local loopback address of 127.0.0.1 and RPORT to 445 instead of the default 139.  At the end, your options should resemble what's shown below:

![image](https://user-images.githubusercontent.com/47866734/113493416-1e16dd00-94ad-11eb-9d09-36ffd9466e5e.png)

Once those changes have been made, open up Wireshark on your VM and be ready to capture traffic.  Once Wireshark has been opened and traffic has begun being captured, run the exploit and you should have a root shell on the target.

The first step in the process is to determine what version of SMB is running on the target VM, which can be done through the auxiliary/scanner/smb/smb_version module.  You can search for it by typing **search type:auxiliary smb**, where it will be numbered 58 on the list of modules.  Type **use 58** or **use auxiliary/scanner/smb/smb_version** to switch modules.  Once in that module, you will have to change the RHOSTS value to your target VM's IP address.  Once that's done, you can run the module and discover that the target VM is running Samba version 3.0.20-debian, as seen below:

![image](https://user-images.githubusercontent.com/47866734/113512031-ce79f500-9530-11eb-825f-146a46df1793.png)

To determine if this vulnerability can be exploited, we need to do a little bit of research about this particular version of Samba.  A quick Google search later and we can determine that this particular version corresponds to CVE 2007-2447, which we can search for in Metasploit by typing **search cve:2007-2447**, where only one result will be shown.  Type in **use 0** and be prepared to change the options so that they reflect the below screenshot (with RHOSTS being your target VM IP address and LHOST being your Kali IP):

![image](https://user-images.githubusercontent.com/47866734/113512126-392b3080-9531-11eb-8009-416d93e9070e.png)

Once the options have been all set, the module is now ready to be run.  Type in run, and a reverse TCP handler should have been created on your host machine that opens a command shell session between your Kali VM and the exploited target VM.  This shell, similar to the shell created in Lab 6-1, provides root access onto the system.

![image](https://user-images.githubusercontent.com/47866734/113512198-7d1e3580-9531-11eb-864b-2b18345e7096.png)

# John the Ripper Lab (Lab 9-1)
Exploitation is the third and final phase of a penetration test, where you use the information gathered during the previous two phases to get entry into a target network or system.  To demonstrate this concept, I will be completing and walking through a lab that focuses on password cracking using the tool known as John the Ripper.  [John the Ripper](https://www.openwall.com/john/doc/EXAMPLES.shtml) is not a distant relative of Jack the Ripper, but is actually an open source password cracking tool that can be used in Linux.  Through the /etc/passwd and /etc/shadow files, John the Ripper is able to create a separate file to crack passwords with.  For this lab, I used a Target VM known as Target1 that was provided by my professor and all VMs have to have their network adapters set to **HOST ONLY**.  Your results may be different if you try this in a different environment, but the process will nonetheless be the same.  In order to run John the Ripper on Kali Linux, please follow the below steps: 

1. Scp the /etc/passwd and /etc/shadow files from the target machine onto the Kali machine
2. If scp is not working, change the network adapter on your NAT for a moment and run the commands **sudo apt-get install ssh** and **sudo service start ssh**
3. Move the /etc/passwd and /etc/shadow files to a new directory, I created a new directory under /home/kali called John-Ripper
4. Navigate to the directory you moved the /etc/passwd and /etc/shadow files to and elevate to root
5. As root, execute: **umask 077**
6. As root, execute: **unshadow passwd shadow > mypasswd** (directories are dependent on file location)
7. Run the command **john mypasswd**

The command **john mypasswd** can take forever to run if you let it, but the best approach is to simply let it run for a couple of minutes and then stop it early, as if you don't, it might not find anything else useful.  Once John the Ripper has finished, or faced early termination, the output will look similar to this:

![image](https://user-images.githubusercontent.com/47866734/113493119-b19ade80-94aa-11eb-9f38-a25b4b8dd7ee.png)