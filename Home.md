# Antsle Study Abroad Environment
For my Capstone project, I created a virtualized environment on the Antsle One virtual private cloud appliance to determine whether Champlain College ITS (Information Technology and Sciences) courses can be taught and run effectively virtually, with a particular emphasis on CNCS (Computer Networking and Cybersecurity) courses.  Antsle acts as a virtual private cloud, where you can create Antlets (Antsle's virtual machines) with Windows or Linux and run them like you would a VM on your own environment.  The Antsle One appliance is ready to go once it arrives and is fairly compact, meaning that adapting the environment to fit the Antsle One isn't an issue, all you need is a power outlet and an Ethernet connection.  

I studied abroad in Dublin, Ireland for the Fall 2019 semester, where the only technical course that I took was Scripting and Automation (SYS 320).  The computers in the computer lab aren't nearly up to the computational standards that ITS labs are on main campus.  For this particular course, we had to submit our code as PDF documents, and eventually, the course had to be remote taught from Burlington by an ITS professor.  As a result, not many ITS students study abroad because of a Fear of Falling Behind.  My hope with this Capstone is that my findings could potentially help to encourage more ITS students, and CNCS students specifically, to study abroad and experience more of the world, as it is a wonderful experience.

# Capstone Objectives
* Learn how to operate the Antsle appliance to facilitate the creation of Antlets
* Upgrade the Antsle software to current version
* Simulate a classroom environment on the Antsle appliance with multiple student accounts each given multiple Antlets
* Create a simulated environment for SYS 320 - Automation & Scripting, to test multiple weeks worth of labs for feasibility of remote learning
* Create a simulated environment for NET 330 - Network Design, to test multiple weeks worth of labs for feasibility of remote learning
* Create a simulated environment for SEC 335 - Ethical Hacking & Penetration Testing, to test multiple weeks worth of labs for feasibility of remote learning
* Implement remote access methods for Antlets to be accessed both inside and outside of the LAN without needing to go through antMan first
* Document the above processes to allow for replication of my work

# Capstone Outcomes
* Successfully operated the Antsle appliance and facilitated the creation of Antlets
* Upgraded antMan (Antsle's front end GUI) to the most up to date version
* Simulated a classroom environment on the Antsle with multiple student accounts, each with a Windows machine and a CentOS web server
* Successfully created a simulated environment for SYS 320 on the Antsle appliance with a CentOS and Windows Antlet, where I was able to successfully create both PowerShell and Bash scripts linked in the Code repository and in documentation
* Successfully created a simulated environment for NET 330 on the Antsle environment, where I created Packet Tracer simulated networks and used HAProxy to setup redundant web servers
* Successfully created a simulated environment for SEC 335 on my local PC to replicate the three phases of a pen test, Recon, Vulnerability Scan, and Exploit using various tools such as Metasploit and Nmap
* Implemented port forwarding and virtual NICs to allow Antlet access on the local LAN
* Implemented TeamViewer on a Windows Antlet and a SoftEther VPN server on my local PC to allow connection to Antlets from outside of the lcoal LAN
* Documented the above processes in the below linked documentation pages

# Documentation Explanation
The documentation for my Capstone is split into seven main pages, plus the References page.  The first page linked, called Capstone Building Blocks, contains links to pages that reference the actions that I took prior to starting any design projects or other sprint projects.  These include topic decomposition, as well as the initial exploration of my chosen Capstone topic and another topic that I didn't end up exploring further.

Each of the Design Project and Sprint pages linked below act as their own home page, containing links to the video demo recordings, documentation, references, reflections, and the Kanban dasboard that I relied upon for project management.  Each page also contains a summary of the goals for that particular project, as well as a conclusion that sums up my findings for that project.  

Design Projects 1 and 2 were the sprints that I completed during the Fall 2020 semester.  These Design Projects focused on getting my bearings with the Antsle appliance, creating Antlets for the first time, as well as updating the software to be up to date.  Design Project 1 involved the actual setup of the Antsle appliance, as well as creating Antlets for the first time.  Design Project 2 involved upgrading the Antsle One appliance, upgrading the software on the appliance, as well as determining the hardware limit to the amount of Antlets that can be run at a single time.

Sprints 1 - 4 were the sprints that I completed during the Spring 2021 semester.  The first three sprints focused on implementing a specific class within a virtual environment.  The first sprint focused on SYS 320, the second sprint focused on NET 330, and the third sprint focused on SEC 335.  The fourth and final sprint is called Pandemic Applications, which focused on being able to access the Antlets without needing to go to antMan first, which would be ideal for an education environment as antMan has very powerful capabilities that should only be restricted to administration.

In addition, my References that I used to help me successfully complete this Capstone have been linked below in the eponymous References page.

# Links to Documentation
* [[Capstone Building Blocks]]
* [[Design Project 1   Introduction to Antsle and Antlet Creation]]
* [[Design Project 2 Upgrading and Testing the Antsle Appliance]]
* [[Sprint 1 - SYS 320]]
* [[Sprint 2 - NET 330]]
* [[Sprint 3 - SEC 335]]
* [[Sprint 4 - Pandemic Applications]]
* [[References]]