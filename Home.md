Welcome to the com.castsoftware.uc.jee.qr.infinite.loops wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a simple quality rule detecting with regexp certain patterns linked to infinite loops in Java.    
It runs at end of application extension point.    


<a name="situation"></a>
# In what situation should you install this extension?    
* When your JEE application uses Java and you want to detected potential infinite loops.    
  

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

Releases 1.0.0 to 1.0.4 are compatible with **all AIP versions from 8.3.15** and above.    
They are **_not compatible_** with AIP versions below 8.3.15.    
Release 1.0.5 and above are compatible with **all AIP versions from 8.3.3** and above.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

CSS only.   


<a name="Configuration"></a>
# Configuration instructions

no configuration required   

<a name="Operation"></a>
# Operation instructions

**Manage** the extension (ServMan) or **INCLUDE** the extension (AIP Console)     

The extension to download from **Download Manager** is the following:    
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/Extension-Downloader.png)

The extension to manage in **Server Manager** is the following:    
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/SRV-ManageExtension.png)   

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

This extension is for any JEE applications.  

<a name="Analysis"></a>
## Analysis processing

Normal process 


<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the log described below:     
**ApplicationExtension log**     

* From CMS interactive execution, select the task `Run extensions after analysis` :    
* ApplicationExtension log fullpath is displayed in the `Statistics` pane as follow:
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/AppLevelLog.png)
* Open the log with Log Viewer   
* Locate the first message : `Running plugin com.castsoftware.uc.jee.qr.infinite.loops...`    
* Read the messages, and check for any Traceback (Python stack trace)     
* If no Traceback, the last 2 messages should include the following summary:  
`STATISTICS for AIA expectation: Number of .java programs scanned : 73  `      
`STATISTICS for AIA expectation: Number of Java artifacts with violation for Infinite Loop pattern: 2`    
==> The second number will be report as violation in Engineering Dashboard.    
* In case of Traceback, please report the issue to your CAST point of contact (This extension is not supported by CAST Support).       


# Sample of abnormal execution
In case of error in extension's code, the following message will be available in CMS Task window, and execution will be aborted:    
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/End_Application_issue.png)

A Traceback will be dumped in the ApplicationExtension log:
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/End_Application_issue_2.png)


<a name="expect"></a>
# What results can you expect?

A new custom quality rule available in Dashboard or with REST API.       

**Search** for this custom quality rule in Engineering Dashboard:    
Use the search feature (and type `exit condition` for instance):      
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/ED_Search.png)

Sample violation display in Engineering Dashboard:   
A bookmark (here in line 28) indicate the anti-pattern detected.     
![](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.jee.qr.infinite.loops/master/ED_violation_sample.png)


<a name="rules"></a>
## List of quality rules

2115000 - Avoid loops with always true exit condition  

This custom quality rule uses basic patterns, so the reported violations are only suspicious loops, not necessary deemed infinite loops.    
Once the result is available in Engineering Dashboard, the Key User must review the entire loop code, and check manually if the rest of the logic allow proper exit conditions, with break, return or exit statements.    


<a name="KnownIssues"></a>
# Known issues

- Not resistant to bookmark error (if the object returned by `my_find_most_specific_object` is not of the desired type (the types that accept a save_violation for the custom property `JEE_QR_Infinite_Loops_CustomMetrics.numberOfWhileTruePattern`.     **==> Fixed in v1.0.3.**    
 
- Quality Rule does not appear in Dashboard, when AIP is < v8.3.15    
This has been discovered lately.    
Root cause : The current implementation (as of v1.0.4) rely on a scope (SETID) that has been introduced in 8.3.15 only.   
**==> Fixed in v1.0.5.**  

<a name="Limitations"></a>
# Limitations and potential enhancements

- does not use dataflow technology : result is basic.  
- simple heuristic : complex patterns are not detected : potential false negative.    
- simple heuristic : detected patterns are most of time false positive, so a manual check on break presence is required.    


<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Private release   

## Version 1.0.1 Release Notes
* Private release 

## Version 1.0.2 Release Notes
* Public release 
* Addition of pattern to skip comments   
* Industrialization of pattern's regexp    

## Version 1.0.3 Release Notes
* Fixed issue RuntimeError: Property Property(JEE_QR_Infinite_Loops_CustomMetrics.numberOfWhileTruePattern,2115001) was not declared as hanlded for that type Type(CAST_SpringMVC_GetOperation,1020039)    
* Release for tests by customer    

## Version 1.0.4 Release Notes
* Fixed issue incorrect counter in log message      
* Refactoring of application level code    
* Restricted download to AIP 8.3.15 and above, due to the usage of a standard SETID available since 8.3.15 only   

## Version 1.0.5 Release Notes
* Moved scope from 559 to 550, the latter being available to all versions of AIP 8.3.x  
* Adapted the QR documentation accordingly    

## Version 1.1.0 Release Notes
* Updated Tools for Master Files compilation and pck generation     
* new InstallScripts folder : moved to 2021 mode, with empty scope.  
