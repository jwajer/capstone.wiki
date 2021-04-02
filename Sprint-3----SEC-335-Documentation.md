# Sprint 3 - SEC 335
The third sprint of the semester was focused on determining whether SEC 335 - Ethical Hacking & Penetration Testing, can be run on the Antsle appliance.  In order to test this, I met with Adam Goldstein, one of the professors for the course at Champlain College, to determine what students need.  The main resource students need is a Kali VM to act as the threat actor, with various Windows and Linux targets being used at different points of the semester depending on the focus for that unit.

Out of the three courses that I tested for my Capstone, this was the course that I expected would give me the most trouble with the Antsle, and my thoughts were not unfounded.  The Kali template image on the Antsle appliance that I was supplied was based on Kali version 2016.1, which was created in 2016.  I was able to update this to 2021.1, but the GUI was not able to be upgraded without throwing errors.  In addition, uploading ISO files to the Antsle appliance weren't able to be successfully made into new Antlets, and this was sown over multiple different ISO files.

As a direct result of these findings, I had to pivot the method with which I tested the remote capability of the course.  The way that I tested the remote capabilities for this Capstone was to create a vSphere environment on my local desktop PC, which has an 8 Core 16 Thread CPU and 32 GB of RAM, significantly more than the Antsle appliance.  This means that I won't have to worry as much about the hardware constraints of the system that I'm using to run the course for testing.

I still have access to the SEC 335 Canvas shell from when I took the course, so I was able to leverage that resource in order to replicate labs that students will complete in the course.  After reviewing the material, I am taking a similar approach to NET 330 where I take three weeks worth of labs and replicate them on my virtual environment.  From there, I will provide detailed step by step documentation of the entire process from VM creation to doing the actual labs in the virtual environment.  From this standpoint, this documentation will be fairly similar in structure and length to the documentation of NET 330.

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

# NMAP Capture Lab (Lab 2-1)

TO BE ADDED

# Metasploit Class Labs (Labs 6-1 and 6-2)

TO BE ADDED

# John the Ripper Lab (Lab 9-1)

TO BE ADDED