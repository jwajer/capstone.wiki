# Sprint 3 - SEC 335
In the third sprint of the Spring 2021 semester, I implemented and tested work that students are expected to complete while taking SEC 335 - Ethical Hacking & Penetration Testing within a virtual environment.  This was done in order to determine the feasibility of running SEC 335 from an Antsle appliance or other similar appliance at study abroad locations such as Champlain's satellite campus in Dublin, where a section of SEC 335 is likely going to be taught in the upcoming Fall semester.  The major objectives of this sprint were:
* Work with Adam to implement SEC 335 curriculum in Antsle or alternative virtual environment if needed
* Determine what resources are needed for each student in the course
* Create a small scale version of the class and run through a few labs
* Demo the above results

## Project Plan
* Milestones and Deliverables
  * [Sprint 3 Milestone](https://github.com/jwajer/capstone/projects/8)
  * [Sprint 3 Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1110cbb8-aa75-4b8c-a494-ad0000f6487d) **Need Champlain login to view**
  * [[Capstone Implementation Weekly Reflections]]
* Documentation
  * [[Sprint 3  - SEC 335 Documentation]]
  * [[References]]

## Conclusion
In conclusion, this third sprint was another successful sprint for the Sprint 2021 semester, although it did not happen without some roadblocks in the way that had to be overcome.  At the start of the sprint, I was ready to begin making the class environment within the Antsle appliance as I had done for all previous sprints.  Unlike previous sprints, I needed specific ISO files to use for targets due to their vulnerable nature that I could control and was used to using from the previous course.  After uploading multiple ISO files to the Antsle appliance and attempting to create Antlets out of them, none of them would turn on, providing errors each time.  Once this happened, I had to pivot my strategy for the sprint, so I instead recreated a small SEC 335 environment on my local machine where I could test Ethical Hacking labs.  I used two VMs for this particular task, one Kali VM that had 4 GB of RAM and 2 cores, and a Target VM that had 512 MB of RAM and 1 core.  In hindsight, the Kali VM might not have needed 4 GB of RAM, but it was certainly a freeing feeling not to be worried about hardware constraints as my computer has more hardware resources than the Antsle appliance.  I had no slowdown or issues running the labs on my local machine at all.  In conclusion, I think that SEC 335 can be run in a remote environment, but it should be done in a vSphere type environment where CNCS has control over the servers and can use their own ISOs at will.  Another option would be to increase the hardware capabilities of the Dublin workstations, although that might not be as cost effective as getting another server for vSphere.  I have had several courses where we used a virtual vSphere environment, and I have had no issues using it.  I think that Ethical Hacking can be run remote, and I am excited to see where Champlain College takes that possibility in the near future.