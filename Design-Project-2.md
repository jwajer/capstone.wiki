# Project 2 - Upgrading and Testing the Antsle Appliance
In this design project, I am going to upgrade and test the Antsle One appliance that was sent to me by Adam Goldstein to hopefully better determine what the computational limits of the Antsle appliance that I have are.  The major steps and deliverables of this project are:
* Upgrade the software on the Antsle
* Simulate a small classroom environment
* Determine the computational limits of the Antsle appliance

## Project Plan
* Milestones and Deliverables
  * [Project 2 Milestone](https://github.com/jwajer/capstone/projects/2)
  * [Project 2 Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6afd1af1-b923-4971-b3a5-ac78018abbf1) **Need Champlain login to view**
* Documentation
  * [[Project 2 Documentation]]
  * [[References]]

## Conclusion
In conclusion, it was another relatively successful design project, aside from part of one of the deliverables, which I elected not to complete due to potential risks.  This part was the upgrading of edgeLinux, which carries risks with unknown benefits, which I go more in depth into within the documentation and Kanban project board.  Other than that, the design project was a success.  I was able to determine the hard limit of Antlets that can be run on the Antsle appliance that I can have, which is 8 (4 CentOS web servers and 4 Windows 10 Desktop Antlets).  This limit was found through trial and error and was determined by the point at which CPU usage would be constantly pinned to 99% with no decrease.  I was also able to simulate a small simple classroom environment, with each fake student being assigned a web server and a Windows 10 Antlet, being able to SSH into the CentOS web server using PuTTY that's installed on the Windows 10 Antlet.