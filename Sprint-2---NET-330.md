# Sprint 2 - NET 330
In the second sprint of the Spring 2021 semester, I implemented and tested work that students are expected to complete while taking NET 330 - Network Design within the Antsle virtual environment.  This was done in order to determine the feasibility of running NET 330 from an Antsle appliance or other similar appliance at study abroad locations such as Champlain's satellite campus in Dublin, where a cohort section is being discussed for NET 330.  The major objectives of this sprint were:
* Work with Adam to implement NET 330 curriculum in Antsle
* Determine what resources are needed for each student in the course
* Create a small scale version of the class and run through a few labs
* Demo the above results

## Project Plan
* Milestones and Deliverables
  * [Sprint 2 Milestone](https://github.com/jwajer/capstone/projects/7)
  * [Sprint 2 Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=21156a4c-a9d7-4896-a870-aceb0114015c) **Need Champlain login to view**
  * [[Capstone Implementation Weekly Reflections]]
* Documentation
  * [[Sprint 2  - NET 330 Documentation]]
  * [[References]]

## Conclusion
In conclusion, this was yet another successful sprint for the Spring 2021 semester.  I was able to successfully test labs that utilized both Packet Tracer and an HAProxy frontend for two backend web servers.  Conducting the test and configuration for HAProxy proved to be no issue on Linux Antlets that had 1 GB of RAM and 1 vCPU core assigned each.  In regards to the Windows Antlet, it initially had 2 GB of RAM assigned and 1 vCPU core assigned to it.  After some time with Packet Tracer and using the system, I elected to double its allocated RAM to 4 GB, which greatly improved system usability and decreased the overall "lag" when using the system.  As a result of this, 4 GB of RAM is the minimum amount that I would have if using a program such as Packet Tracer extensively.  After increasing the RAM to 4 GB on W10-1, using Packet Tracer and Windows in general proved not to be an issue at all.  Now that the sprint is complete, I can say with confidence that NET 330 can be run in an Antsle virtual environment.  The Dublin campus has a computer lab with Windows computers already.  Although I don't know the amount of RAM they have off hand, I would imagine that it is at least 4 GB per computer, if not more.  Therefore, if this class were to be taught in Dublin or another study abroad campus, I would advise running Packet Tracer and other Windows based programs off the existing Windows PCs while using an Antsle appliance or similar appliance to run the Linux Antlets / VMs.