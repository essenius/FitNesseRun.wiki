# Introduction to FitNesseRun
FitNesseRun is an Azure Pipelines task to enable integration of [FitNesse](http://fitnesse.org) test runs in your pipelines. This extension contains two tasks: 
* FitNesseConfig takes care of configuring FitNesse by generating the required configuration file based on parameters
* FitNesseRun allows you to run a FitNesse test or suite on an existing FitNesse wiki (Call mode), or by executing an instance of FitNesse on the agent (Execute mode). The result is transformed into an NUnit 3 file, which can be published into Azure DevOps via a Publish Test Results task.

## FitNesseConfigure


Parameter	| Description	| Default
---|---|---
Package Folder	|The folder that contains additional packages to be installed|	.
Target Folder	|Data folder for FitNesse, where wiki and fixture folders are created|	.
Desired port	|Port to run the FitNesse instance on|	9123
SLIM Port	|First port to run the SLIM server on|	8085
SLIM Pool Size	|Pool size for SLIM (starts from SLIM Port)|	5
SLIM timeout	|Timeout for the SLIM server (seconds)|	30
Cleanup Target	|Clear data folder before copying in package data|	true
Unblock Ports	|Open firewall for incoming traffic on the FitNesse/FitSharp ports|	false

## FitNesseRun
The FitNesseRun task doesn’t take care of deploying FitNesse itself, the Wiki pages, or the fixtures for FitNesse, so you need to do that beforehand. If you use the Execute mode, you can do that e.g. via installing universal packages containing those artifacts,  including them in your pipeline artifacts, etc. If you use Call mode to a remote FitNesse instance, you need some kind of remote copy facility to update the test cases and fixtures.
