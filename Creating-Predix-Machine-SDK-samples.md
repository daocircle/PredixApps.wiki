I'm using Ubuntu with all needed tools below (no DevBox). If you are Ubuntu(Linux) users, chances are you already have Maven and git.

* CloudFoundry CLI
* Maven
* Git

Main Predix link for installing these tools are shown at : 
https://www.predix.io/resources/tutorials/tutorial-details.html?tutorial_id=1742&tag=1750&journey=Setup%20Raspberry%20Pi%20for%20Predix&resources=1785,1741,1742,1743

One important thing to handle is creating your settings.xml at your .m2 directory. If you are unlucky, you will hit predix.io online page asking you to put <server> section with <id>artifactory.external</id> as well as your username and password(API key).  This will not compile your sdk samples.

Instead, get a settings.xml file from github, and just replace username and password. You can download it from 
https://github.com/PredixDev/predix-rmd-ref-app/blob/master/docs/settings.xml as RAW.

Finally at your predixmachine sdk samples/sample directory, issue maven command "mvn clean install". It will compile all the samples under that directory successfully.




