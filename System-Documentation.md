## Introduction

i2b2 is a software originally developed at Harvard University for analyzing medical data. The Software is provided as a Web- & Java-Application and makes it easy for a user to do research on his data with simple Drag&Drop gestures without any technical background. For higher level analysis jobs, easy to use R scripts are made accesible, too.

## Architecture

![i2b2_stack](https://cloud.githubusercontent.com/assets/2177801/7408761/699bbedc-ef20-11e4-8c6e-3e5fcb32934e.png)

![communication](https://cloud.githubusercontent.com/assets/2177801/7903878/e6e18f48-07e9-11e5-9606-8e2d141943be.png)

The System consists of three independent main components. The Web-Frontend, The Core-Application-Backend and finally the data-sources.

The Frontend is written in HTML & JavaScript and thus accessible via any Web-Browser. It gives the user intuitive options to aggregate his data. Any request is send to the Core-Application via a secure PHP-Proxy to protect the actual application.

The Core-Application consists of many standalone Cells which provide a certain functionality. They are written in Java and run as modules in a JBoss-Application-Server. Communication with the cells is provided via a RESTful API. The Project-Management-Cell (PM) ... . The Ontology-Cell (ONT) organizes given properties of our data in a tree-like structure. The Data-Repository-Cell (CRC) is the main interface to query our data. The Workplace-Cell (WORK) gives a user several options to organize his work with the tool, e.g. saving and sharing queries & results. The Indentity-Management-Cell (IM) ... . The File-Repository-Cell (FR) ... . The GIRIX-Cell (GIRIX) provides R-Scripts which analyze the i2b2 data concerning several aspects.

The data associated with i2b2 is distributed via two Database-Management-Systems. For administrative data etc. a PostgreSQL database is accessed. For the main big data queries, a much faster and OLAP-focused DBMS is required. This functionality is provided by HPCC, a distributed NoSQL DBMS.

## Processflow

### CRC

![crc](https://cloud.githubusercontent.com/assets/2177801/7516396/4e852b88-f4cf-11e4-905d-e0fb1c3e4c3d.png)

### GIRIX

![girix](https://cloud.githubusercontent.com/assets/2177801/7516403/56025bb0-f4cf-11e4-86b9-111e24074461.png)

## Networking

![network](https://cloud.githubusercontent.com/assets/2177801/8280622/4a5db492-18df-11e5-9303-dc353fa55898.png)