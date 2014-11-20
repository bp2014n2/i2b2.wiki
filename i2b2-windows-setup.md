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

##### Ant 
Ant needs to be installed ([Download here](http://ant.apache.org/bindownload.cgi))  
Environment variable _ANT_HOME_ is set to _path/to/your/ant_ (usually contains a bin folder with _ant_)  
Your _PATH_ contains _%ANT_HOME%\bin_

##### Git  
Git needs to be installed ([Download here](http://git-scm.com/download/win))

##### IIS
_Actually you can use any web server with PHP configured, this guide uses IIS_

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

## 4. i2b2 Server-Common Install (Chapter 4)

## 5. Project Management (PM) Cell Install (Chapter 5)

## 6. i2b2 Administration Module Install (Chapter 6)

## 7. i2b2 Web Client Install (Chapter 7)

## 8. Ontology Management (ONT) Cell Install (Chapter 9)

## 9. Data Repository (CRC) Cell Install (Chapter 10)

# Optional Cells

## 10. Workplace (WORK) Cell Install (Chapter 11)

## 11. File Repository (FR) Cell Install (Chapter 12)

## 12. Identity Management (IM) Cell Install (Chapter 13)