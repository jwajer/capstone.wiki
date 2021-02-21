# Sprint 1 - SYS 320
In the first sprint of the Spring 2021 semester, I implemented and tested work that students are expected to complete while taking SYS 320 - Automation & Scripting within the Antsle virtual environment.  This was done in order to determine the feasibility of running SYS 320 from an Antsle appliance or other similar appliance at study abroad locations such as Champlain's satellite campus in Dublin.  The major objectives of this sprint were:
* Work with Duane to implement SYS 320 curriculum in Antsle
* Determine what resources are needed for each student in the course
* Create a small scale version of the class and run through a few labs
* Demo the above results

## Project Plan
* Milestones and Deliverables
  * [Sprint 1 Milestone](https://github.com/jwajer/capstone/projects/6)
  * [Sprint 1 Panopto Video](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a3d77a44-1b07-424f-9440-acd6014effa4) **Need Champlain login to view**
  * [[Capstone Implementation Weekly Reflections]]
* Documentation
  * [[Sprint 1  - SYS 320 Documentation]]
  * [[References]]

## Conclusion
In conclusion, this was overall a successful first sprint for the Spring 2021 semester.  I was able to successfully test both PowerShell and Bash on the Antsle appliance, and I have specific comments on both.  Bash ran without any issues as Linux isn't nearly as resource intensive as Windows.  In typing such a large main menu function, I had a few typos that I didn't notice at first, but thankfully they were easy to spot and fix.  Several of the commands in the Incident Response section of the menu function won't properly work unless the user running them is a root user.  I had no issues creating or running any of the scripts I made on the CentOS Antlet, even with only 1 GB of RAM and 1 vCPU core.  In regards to PowerShell, it went off without many issues, with the exception of the script ThreatParse.ps1, which was slow to process due to the massive amount of information that it needed to parse on only 2 GB of RAM and 1 vCPU core.  Ideally, I would potentially double both of these values to provide better stability.  After testing both Bash and PowerShell, I believe that it would not be an issue at all to have SYS 320 run off of an Antsle appliance for study abroad locations.  If this class were to be run on an Antsle appliance, then I would highly recommend getting an Antsle appliance with significantly more RAM and CPU cores in order to accommodate a class with up to 15 or 20 students.