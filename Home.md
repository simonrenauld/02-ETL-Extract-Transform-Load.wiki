# ETL- Extract Transform Load Wiki

ETL Stands for extract, transform and load. A data integration process that combines data from multiple data sources into a single, consistent data store that is loaded into a data warehouse or other target system. 

## 1. SQL Server Integration Services

A component of the Microsoft SQL Server database software that can be used to perform a broad range of data migration tasks.

### 1.1. SSIS Installation

[install-sql-server-integration-services-in-visual-studio-2019](https://www.mssqltips.com/sqlservertip/6481/install-sql-server-integration-services-in-visual-studio-2019/)

**Packages Password**:  123456

### 1.2. Push Packages to GIT Hub

Clone SSIS folder to local when starting VS Studio 2019

Click on view on Top of SSIS and select team explorer and connect to Git Hub 

![](https://github.com/simonrenauld/02-ETL-Extract-Transform-Load/blob/main/pics/SSIS_Connect_GIT.PNG)


## 2. Reprocessing with SSIS 

This section describes data manipulation and reprocessing packages in SSIS

### 2.1. Geocoding Package

This section shows to automate a SSIS data flow to get raw customers data and batch geocode Google API. 


![](https://github.com/simonrenauld/02-ETL-Extract-Transform-Load/blob/main/pics/Automate%20Geocoding%20and%20Reprocessing%20in%20SSIS.PNG)

### 2.2. Google sheets Script to Azure

This section shows how to create a Google sheets App script which will be do a trigger export into Azure blob Storage and store information into our SQL database. 
