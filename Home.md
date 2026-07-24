Welcome to the com.castsoftware.labs.esp.scheduler wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Source Preprocessing](#preprocessing)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension adds support for **CA ESP SCHEDULER** source code.  
It modelize the main artifacts as following.

ESPJob
ESPDefinitionfile
ApplicationID
Callto_ESPJob
ESPDSNTrigger
Callto_ESPDSNTrig


<a name="situation"></a>
# In what situation should you install this extension?
When your  application use CA ESP Workload scheduler. This extension creates Schedule and Job object. Use case of the extension is for Imaging. 

<a name="usecases"></a>
## Use cases

This extension provides the following support:
* **Knowledge Discovery** : a green tick indicates that Impact Analysis within Enlighten is supported, as far as links accuracy permits. Imaging is supported.
* **Function Points (transactions)**: a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
* **Sizing**: a green tick indicates that the quality model can measure technical sizes
* **Quality**: a green tick indicates that a minimum set of Quality Rules exists

| Knowledge Discovery | FP count  | Sizing | Quality |
|:-------------------:|:---------:|:------:|:-------:|
| ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/check.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png) | ![](https://github.com/CAST-Extend/resourceALT/blob/master/error.png)| 

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility
This extension is compatible with **all AIP versions 8.3.x**  


<a name="supporteddbms"></a>
# Supported DBMS servers  

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions
Once registered, this extension is integrated into a manual process of a Universal Analysis.  

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions



| Source Type         | Required Extension|  Mandatory/Optional |  
| ------------------- | ----------------- |  ------------------ |
| ESP Files    | *.ESP|                     | 

<a name="preprocessing "></a>
## Preprocessing  
N/A

Create manually a **single Analysis Unit** for all the languages and select the **root** of source code in **Deploy folder**.  
CAST-MS screen-shot:   
![CMS AU](https://github.com/CAST-Extend/com.castsoftware.labs.esp.scheduler/blob/main/AU_selection.JPG)

<a name="analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
* The Universal Ananalyzer engine will run on the selected source code, and save objects in the Analysis Service.  
  * This task produces a log file, important to check.             

<a name="checks"></a>
## Checks to be performed upon analysis    

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described above:
  * Error should be fixed.
  * Warning messages should be explained or fixed         
  * Sample potential Warning messages:   
  `GUID duplicate found  Warning can be ignored.   


* Check Analysis Unit content
  * Check at least that the **AU content** has a reasonable number of ESP Scheduler objects, in line with the source code delivered.    
![AU content](https://github.com/CAST-Extend/com.castsoftware.labs.esp.scheduler/blob/main/AU_Content.JPG) 


<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
|4200006|ESP Job|
|4200007|ESP Definition File|
|4200008|ESP Application ID|
|4200010|Call to Intermediate Unresolved ESP Job|
|4200011|ESP DATASET Trigger|
|4200012|Call to Intermediate Unresolved ESP Dataset Trigger|



<a name="links"></a>
## List of links between custom objects
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
|callLink	|Callto_ESPDSNTrig|	ESPDSNTrigger|	
|callLink	|ESPJob|	ESPJob|	
|callLink	|ESPJob|	ESPDSNTrigger|	
|callLink	|ESPJob|	Callto_ESPJob|	
|callLink	|ESPDSNTrigger|	Callto_ESPDSNTrig|	
|callLink	|Callto_ESPJob|	ESPDSNTrigger|	
|callLink	|ESPDSNTrigger|	ESPJob|	
|matchLink	|Callto_ESPJob|	ESPJob|	
|callLink	|ESPDefinitionfile|	ESPJob|	



<a name="graphical"></a>
## Sample graphical view in Enlighten
![Complete_Flow](https://github.com/CAST-Extend/com.castsoftware.labs.esp.scheduler/blob/main/Complete_Flow.JPG)


<a name="rules"></a>
## List of quality rules 

None


<a name="knownIssues"></a>
# Known issues
None

<a name="limitations"></a>
Possible enhancements:
NA

<a name="rn"></a>
# Release Notes
## Version 1.0.0
Initial version created by Labs Community.
## Version 1.0.1
link between ESPJOB to JCL job.
Link between ESP DSN Trigger dataset to JCL Dataset.
## Version 1.0.2
Fixed Minor bug.
## Version 1.0.3
Updated Pre processor
## Version 1.0.5
Deleted logging statements
## Version 1.0.6
Fixed performance issue
## Version 1.0.7
Fixed false links issue
## Version 1.0.8
Fixed performance issue seen in very large application by initializing few list fields before the start of every file processing.
## Version 1.0.9
Link is created between ESP scheduler definition file and ESP JOB.
## Version 1.0.10
Intermediate ESP objects are deleted and escalated links to callees are created.
## Version 1.0.11
Fixed issue with update knowledge base tool
## Version 1.0.12
1. ESP Job is set as Transaction Entry Point
2. Call to Intermediate ESP job with no outgoing links are set as end point
3. Call to Intermediate Dataset Trigger with no outgoing links are set as end point

## Version 1.0.13
1. created match link for pattern 
JOB N0820TTX.%ESP 
2. support RELEASE command without ADD

## Version 1.0.14
Added Linux compatability

## Version 1.0.15
fixed guid issue

## Version 1.0.16
fixed dataset pattern issue

## Version 1.0.17
fixed endapp issue