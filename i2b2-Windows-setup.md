# Table of contents

1. [Prerequisites](#1-prerequisites)
2. [Database setup](#2-database-setup-chapter-3)
3. [JBoss setup](#3-jboss-setup-chapter-24)
4. [i2b2 Server-Common Install](#4-i2b2-server-common-install-chapter-4)
5. [Project Management (PM) Cell Install](#5-project-management-pm-cell-install-chapter-5)
6. [i2b2 Administration Module Install](#6-i2b2-administration-module-install-chapter-6)
7. [i2b2 Web Client Install](#7-i2b2-web-client-install-chapter-7)
8. [Ontology Management (ONT) Cell Install](#8-ontology-management-ont-cell-install-chapter-9)
9. [Data Repository (CRC) Cell Install](#9-data-repository-crc-cell-install-chapter-10)
10. [Workplace (WORK) Cell Install](#10-workplace-work-cell-install-chapter-11)
11. [File Repository (FR) Cell Install](#11-file-repository-fr-cell-install-chapter-12)
12. [Identity Management (IM) Cell Install](#12-identity-management-im-cell-install-chapter-13)

This guide follows the [i2b2 Installation Guide](https://www.i2b2.org/software/projects/hivecore/i2b2core-doc-1704.zip) and differs only slightly  
This guide aims on **64-bit** machines

# Common install

## 1. Prerequisites

##### JDK  
JDK 7 64-bit needs to be installed ([Download here](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html))  
Environment variable _JAVA_HOME_ is set to _path/to/your/Java/jdk_ (usually contains a bin folder with _javac_)  
Your _PATH_ contains _%JAVA_HOME%\bin_

Tutorial how to have multiple JDKs installed on a Mac: ([Here](http://www.jayway.com/2014/01/15/how-to-switch-jdk-version-on-mac-os-x-maverick/))

##### Ant 
Ant needs to be installed ([Download here](http://ant.apache.org/bindownload.cgi))  
Environment variable _ANT_HOME_ is set to _path/to/your/ant_ (usually contains a bin folder with _ant_)  
Your _PATH_ contains _%ANT_HOME%\bin_

    sudo apt-get install ant
(You can use [Homebrew](http://brew.sh/) instead of apt-get on a Mac)

##### Git  
Git needs to be installed ([Download here](http://git-scm.com/download/win))
    
    sudo apt-get install git;
(You can use [Homebrew](http://brew.sh/) instead of apt-get on a Mac)

##### IIS
_Actually you can use any web server with PHP configured, this guide uses IIS_
_You can use Mamp Pro on a Mac_

Internet Information Services needs to be activated on your Windows Machine  
Activation:
 
1. Open Control Panel -> Programs and Features -> Turn Windows features on or off
2. Select Internet Information Services if not
3. **Important:** Also select CGI seperatly in Internet Information Services -> World Wide Web Services -> Application Development Features -> CGI as it would lead to exceptions
4. OK
5. System may restart after activation

## 2. Database setup (Chapter 3)
You can use our PostgreSQL-Server located at 54.93.194.65.  
For detailed information on how to set up a database locally, see [here](https://github.com/BP2014N2/i2b2/wiki/Database-setup)

## 3. JBoss setup (Chapter 2.4)
Download, save and unzip this [file](http://54.93.194.56/jboss.zip).  
Set the environment variable _JBOSS_HOME_ to _path\to\your\jboss_  
Open an administrator command prompt/terminal and locate the _JBOSS_HOME\bin_ folder  

On Windows execute the following commands

~~~
service install
sc config JBAS72SVC start=auto
net start JBAS72SVC
~~~

On Mac use the following command:

    sudo sh standalone.sh

Close the command prompt/terminal  
Check [http://localhost:9090/](http://localhost:9090/) for the JBoss start page  
Check wether [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices) responds with a list of services  

## 4. i2b2 Server-Common Install (Chapter 4)
Clone our git Repository (https://github.com/bp2014n2/i2b2.git)  
Stop the JBoss service. 
On Windows by executing the following command from an administrator command prompt  

    `net stop JBAS72SVC`

On Mac via _crtl + c_

In the your local copy of the repository, navigate to the edu.harvard.i2b2.server-common, open a command prompt and execute this command  

    `ant clean dist deploy jboss_pre_deployment_setup`

## 5. Project Management (PM) Cell Install (Chapter 5)
Make sure the JBoss service is stopped (see above)  
In the your local copy of the repository, navigate to the _edu.harvard.i2b2.pm_  
If you use another database than 54.93.194.65, you need to adjust the _etc/jboss/pm-ds.xml_ file  
Now open a command prompt and execute this command 
 
    `ant -f master_build.xml clean build-all deploy`  

Start the JBoss service

When opening [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices), PMService should be listed  

## 6. i2b2 Administration Module Install (Chapter 6)
In your local copy of the repository, find the admin folder  
Copy it to your WebServers root (e.g. _C:\inetpub\wwwrot_) or define a host that has its webroot to the admin folder. 
Open [http://localhost/admin](http://localhost/admin)  
Try logging in with the following credentials  
**username:** i2b2  
**password:** demouser

## 7. i2b2 Web Client Install (Chapter 7)
In your local copy of the repository, find the webclient folder  
Copy it to your WebServers root (e.g. _C:\inetpub\wwwrot_) or define a host that has its webroot to the webclient folder.
Open [http://localhost/webclient](http://localhost/webclient)  
Try logging in with the following credentials  
**username:** demo  
**password:** demouser  
**i2b2 Host:** Elsevier

## 8. Ontology Management (ONT) Cell Install (Chapter 9)
Make sure the JBoss service is stopped (see above)  
In your local copy of the repository, navigate to the _edu.harvard.i2b2.ontology/etc/spring_ folder and open the _ontology_application_directory.properties_ file  
Set _edu.harvard.i2b2.ontology.applicationdir_ to your _JBOSS_HOME/standalone/configuration/ontologyapp_  
**Important:** Use _/_ in the _edu.harvard.i2b2.ontology.applicationdir_ **NOT** _\_  
If you use another database than 54.93.194.65, you need to adjust the _etc/jboss/ont-ds.xml_ file  
Now open a command prompt in the _edu.harvard.i2b2.ontology_ folder and execute this command  
`ant -f master_build.xml clean build-all deploy`  
Start the JBoss service 
When opening [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices), OntologyService should be listed

## 9. Data Repository (CRC) Cell Install (Chapter 10)
Make sure the JBoss service is stopped (see above)  
In your local copy of the repository, navigate to the _edu.harvard.i2b2.crc/etc/spring_ folder and open the _crc_application_directory.properties_ file  
Set _edu.harvard.i2b2.crc.applicationdir_ to your _JBOSS_HOME/standalone/configuration/crcapp_  
**Important:** Use _/_ in the _edu.harvard.i2b2.crc.applicationdir_ **NOT** _\_  
If you use another database than 54.93.194.65, you need to adjust the _etc/jboss/crc-ds.xml_ and _etc/spring/CRCLoaderApplicationContext.xml_ file  
Now open a command prompt in the _edu.harvard.i2b2.crc_ folder and execute this command  
`ant -f master_build.xml clean build-all deploy`  
Start the JBoss service
When opening [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices), QueryToolService should be listed

# Optional Cells

## 10. Workplace (WORK) Cell Install (Chapter 11)
Make sure the JBoss service is stopped (see above)  
In your local copy of the repository, navigate to the _edu.harvard.i2b2.workplace/etc/spring_ folder and open the _workplace_application_directory.properties_ file  
Set _edu.harvard.i2b2.workplace.applicationdir_ to your _JBOSS_HOME/standalone/configuration/workplaceapp_  
**Important:** Use _/_ in the _edu.harvard.i2b2.workplace.applicationdir_ **NOT** _\_  
If you use another database than 54.93.194.65, you need to adjust the _etc/jboss/work-ds.xml_ file  
Now open a command prompt in the _edu.harvard.i2b2.workplace_ folder and execute this command  
`ant -f master_build.xml clean build-all deploy`  
Start the JBoss service
When opening [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices), WorkplaceService should be listed

## 11. File Repository (FR) Cell Install (Chapter 12)
Make sure the JBoss service is stopped (see above)  
In your local copy of the repository, navigate to the _edu.harvard.i2b2.fr/etc/spring_ folder and open the _fr_application_directory.properties_ file  
Set _edu.harvard.i2b2.fr.applicationdir_ to your _JBOSS_HOME/standalone/configuration/frapp_  
**Important:** Use _/_ in the _edu.harvard.i2b2.fr.applicationdir_ **NOT** _\_  
Now open a command prompt in the _edu.harvard.i2b2.fr_ folder and execute this command  
`ant -f master_build.xml clean build-all deploy`  
Start the JBoss service 
When opening [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices), FRService should be listed

## 12. Identity Management (IM) Cell Install (Chapter 13)
Make sure the JBoss service is stopped (see above)  
In your local copy of the repository, navigate to the _edu.harvard.i2b2.im/etc/spring_ folder and open the _im_application_directory.properties_ file  
Set _edu.harvard.i2b2.im.applicationdir_ to your _JBOSS_HOME/standalone/configuration/imapp_  
**Important:** Use _/_ in the _edu.harvard.i2b2.im.applicationdir_ **NOT** _\_  
If you use another database than 54.93.194.65, you need to adjust the _etc/jboss/im-ds.xml_ file  
Now open a command prompt in the _edu.harvard.i2b2.im_ folder and execute this command  
`ant -f master_build.xml clean build-all deploy`  
Start the JBoss service
When opening [http://localhost:9090/i2b2/services/listServices](http://localhost:9090/i2b2/services/listServices), IMService should be listed

## 13. Startup Script (Unix)
Take a look at the startup script for the i2b2 installation on our server. Adjustments are needed for installing software (e.g. use brew instead of apt-get).