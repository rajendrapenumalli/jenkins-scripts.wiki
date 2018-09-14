### Jenkins Master Slave Architecture
Jenkins uses a Master-Slave architecture to manage distributed builds. 
In this architecture, Master and Slave communicate through TCP/IP protocol.
In master-slave architecture of Jenkins, master represents basic installation of Jenkins and it handles all tasks for build system.

Jenkins master is used to handle following things:
* Scheduling build jobs.
* Dispatching builds to the slaves for the actual execution.
* Monitor the slaves (possibly taking them online and offline as required).
* Recording and presenting the build results.
* A Master instance of Jenkins can also execute build jobs directly.


### References:
1. http://www.infobeans.com/opensourceblog/miscellaneous/jenkins-master-slave-configuration/