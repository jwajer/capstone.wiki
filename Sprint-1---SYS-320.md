# Sprint 1 - SYS 320
In the first sprint of the Spring 2021 semester, I implemented and tested work that students are expected to complete while taking SYS 320 - Automation & Scripting within the Antsle virtual environment.  This was done in order to determine the feasibility of running SYS 320 from an Antsle appliance or other similar appliance at study abroad locations such as Champlain's satellite campus in Dublin.  The major objectives of this sprint were:
* Work with Duane to implement SYS 320 curriculum in Antsle
* Determine what resources are needed for each student in the course
* Create a small scale version of the class and run through a few labs
* Demo the above results

## Project Plan
* Milestones and Deliverables
  * [Sprint 1 Milestone](https://github.com/jwajer/capstone/projects/6)
  * [Sprint 1 Panopto Video]() **Need Champlain login to view**
* Documentation
  * [[Sprint 1  - SYS 320 Documentation]]
  * [[References]]

## Conclusion
In conclusion, it was another relatively successful design project, aside from part of one of the deliverables, which was partially unsuccessful.  This part was the upgrading of edgeLinux, which carries risks with unknown benefits, which I go more in depth into within the documentation and Kanban project board.  Other than that, the design project was a success.  I was able to determine the hard limit of Antlets that can be run on the Antsle appliance that I can have, which is 8 (4 CentOS web servers and 4 Windows 10 Desktop Antlets).  This limit was found through trial and error and was determined by the point at which CPU usage would be constantly pinned to 99% with no decrease.  I was also able to simulate a small simple classroom environment, with each fake student being assigned a web server and a Windows 10 Antlet, being able to SSH into the CentOS web server using PuTTY that's installed on the Windows 10 Antlet.