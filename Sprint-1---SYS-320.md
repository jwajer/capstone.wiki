# Sprint 1 - SYS 320
The first sprint of the Spring 2021 semester was focused on determining whether SYS 320, Automation & Scripting, can be run on the Antsle appliance.  In order to test this, I met with Duane Dunston, the professor for the course at Champlain College to determine the technical requirements for the course.  Through our discussion, Duane told me that all of the students need is one Windows 10 VM and one CentOS VM.  Thankfully, that's the exact setup that I had created within the Antsle appliance last semester, so the environment was all ready to go.  SYS 320 was actually the course that inspired the creation of this Capstone project due to my experience with this class while studying abroad in Dublin, Ireland.  The class was taught in... less than ideal conditions, with students submitting their code as PDF documents and not learning as much as they wanted to.  Towards the end of the semester, Duane came in to remote teach the class from his office in Burlington and taught us for the final weeks of the semester.

In order to replicate this course within the Antsle environment, Duane provided me with the first few weeks of material from both the Bash and PowerShell sections of the course, each of which make up half of the course.  After reviewing the material provided to me by Duane, I noticed that while the PowerShell section was relatively similar to what I remember, the Bash section of the course was much different.  This was mainly due to the introduction of learning about Wireguard, an open-source VPN solution.  During this first sprint, I implemented the labs that Duane provided on the Antlets to determine the feasibility of running the class in an Antsle based environment.  At the end of this documentation, I will give my final opinion on the feasibility of running the class within an Antsle based environment.

# Powershell
The first section that I tested was PowerShell as that was what I was more familiar with compared to Bash.  PowerShell is taught second in the course that Duane currently teaches, but was taught first in the version of the course that I took in Dublin.  I went through the first few weeks worth of labs and ran them on the Antsle appliance.  To avoid unnecessary cluttering of documentation, I won't go over each of the scripts line by line, but instead I provide a summary of the scripts' purpose and will also post links to the scripts within the documentation, which will be uploaded to this GitHub repository.

Before running any PowerShells scripts, you will likely need to change the execution policy of PowerShell, which will allow non-admin users to run PowerShell scripts.  The steps to do this are laid out below:
1. Open up PowerShell as an administrator
2. Run the command Set-ExecutionPolicy unrestricted
3. Close PowerShell and run some scripts

## Script 1 - Sending an Email
The first script involves sending an email from within a PowerShell script from a mail server on Champlain's local network to the student's school email.  It is a fairly simple script that's only around a dozen lines in length, but nonetheless forms an important foundation for the work to come in the course in regards to PowerShell.  Linked below is the script itself, where I have commented each section of the script with its purpose, making it easily replicated by other students or instructors in the future.

## Script 2 - Parsing Threat Intelligence
The second script is the most involved script of the three, and it also takes the most amount of time and computational resources to process.  The script's purpose is to download two files from websites that contain malicious IP addresses.  These IP addresses are then collated and added into an IP list, which is then purged of duplicates.  After the duplicates have been purged, the IP addresses are placed into the syntax iptables -A INPUT -s IP -j DROP.  This is done so that the .bash file created can be run and the IPs can be added to a ban list on a user's firewall. 

## Script 3 - SSH
The third and final PowerShell script involves creating an SSH session with a partner VM, which in this case was the corresponding student's CentOS Antlet.  Once the SSH session has been generated, the user is able to run commands on the remote host and receive the output of said commands.  The user can also use SCP to send or receive files to/from the remote host.  In order to run and execute this script, there are some prerequisites that are necessary which are detailed below:
1. Open up an admin PowerShell window
2. Run the command find-module *ssh*
3. You will be asked to install NuGet, press Y to install

It is possible that you will encounter issues while installing NuGet as I did.  Below I will list the steps that I found that were able to fix this issue for me:
1. Run the command **[Net.ServicePointManager]::SecurityProtocol** to find the security protocols defined in the system.  If a TLS version below 1.2 is listed, proceed with the rest of the steps
2. Set strong cryptography on 64 bit .Net framework by running **Set-ItemProperty -Path 'HKLM:\SOFTWARE\Wow6432Node\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value '1' -Type DWord**
3. Set strong cryptography on 32 bit .Net framework by running **Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\.NetFramework\v4.0.30319' -Name 'SchUseStrongCrypto' -Value '1' -Type DWord**
4. Run the command **[Net.ServicePointManager]::SecurityProtocol** once again and you should see that TLS 1.2 is now supported
5. Run the command find-module *ssh* once again and press Y to install NuGet, which should work now

Once the above fix has been applied, or if the fix wasn't needed at all, you can now install the necessary PowerShell package and create the third PowerShell script:
1. Run Install-Module Posh-SSH
2. Run Get-Command -Module Posh-SSH

# Bash
Once I was finished testing PowerShell, I moved onto the second section of the course, Bash scripting.  Unlike PowerShell, I tested PowerShell on the CentOS Antlet as Bash scripting is typically done on Linux machines.  Similar to PowerShell, I went through the first couple of weeks of the curriculum on Bash scripting, re-creating the scripts that Duane would want students to execute during the course.  To avoid unnecessary cluttering of documentation, I won't go over each of the scripts line by line, but instead I provide a summary of the scripts' purpose and will also post links to the scripts within the documentation, which will be uploaded to this GitHub repository.  One of the tasks that students accomplish in their first couple of weeks in the Bash section of SYS 320 is to create and implement a WireGuard VPN connection between their Linux VM and another VM. I was considering doing this as a part of this current sprint cycle, but I elected to move WireGuard to Sprint 4 - Pandemic Applications as that would fit the overall theme of that sprint cycle better in my opinion.  Instead, I re-created some of the scripts that I made during my time in SYS 320 in order to test the system.

## Creating Menus
One of the major tasks that occurs within the Bash segment of SYS 320 is creating menus within Bash to make it easier for users who might not be familiar with Linux to accomplish tasks.  The first script that I created was a menu script that allows users to execute a variety of administrative and VPN related tasks.  The admin section of the menu allows a user to see what is running on the system at that given time as well as see inbound and outbound connections.  The VPN menu section of the menu script allows add or delete VPN users, as well as go back to either the main menu or admin menu.