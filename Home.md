# Introduction to FitNesseRun
FitNesseRun is an Azure Pipelines task to enable integration of [FitNesse](http://fitnesse.org) test runs in your pipelines. This extension contains two tasks: 
* FitNesseConfig takes care of configuring FitNesse by generating the required configuration file based on parameters
* FitNesseRun allows you to run a FitNesse test or suite on an existing FitNesse wiki (Call mode), or by executing an instance of FitNesse on the agent (Execute mode). The result is transformed into an NUnit 3 file, which can be published into Azure DevOps via a Publish Test Results task.

The tasks don’t take care of deploying FitNesse itself, the Wiki pages, or the fixtures for FitNesse, so you need to do that beforehand. If you use the Execute mode, you can do that e.g. via installing universal packages containing those artifacts,  including them in your pipeline artifacts, etc. If you use Call mode to a remote FitNesse instance, you need some kind of remote copy facility to update the test cases and fixtures.



## FitNesseRun

Section	|Parameter	|Description
---|---|---
Common	|Command	|Call if using a REST call to an existing FitNesse instance; Execute if running FitNesse in 'single shot' mode on the agent
'	|Working Directory|The working directory of the FitNesseRun task. Default is '.'
'	|Test or Suite to run	|the test or suite page that the task needs to run
'	|Result Folder	|The folder where the output files will be placed
'	|Extra Parameters	|Extra variables to be passed to the FitNesse test/suite (format: name1=value1&name2=value2). This can be used to override the value of variables in FitNesse
Call	|Base URI	|The URI of the existing FitNesse instance used
Execute	|Desired Port	|The port that the FitNesse to be executed should run on (will take the next free port if occupied)
'	|Data Folder	|The folder for the FitNesse data (i.e. parent of the FitNesseRoot folder)
'	|Fixture Folder	|The working directory of the FitNesse process, where it expects the fixtures
'	|Application Search Root	|The root folder where the task starts searching for FitNesse and FitSharp. It will take the first match it finds

