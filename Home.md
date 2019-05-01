# Introduction to FitNesseRun
FitNesseRun is an Azure Pipelines task to enable integration of [FitNesse](http://fitnesse.org) test runs in your pipelines. This extension contains two tasks: 
* FitNesseConfig takes care of configuring FitNesse by generating the required configuration file based on parameters
* FitNesseRun allows you to run a FitNesse test or suite on an existing FitNesse wiki, or by executing an instance of FitNesse on the agent. The result is transformed into an NUnit 3 file, which can be published into Azure DevOps via a Publish Test Results task.

The FitNesseRun task doesn’t take care of deploying FitNesse itself, the Wiki pages, or the fixtures for FitNesse, so you need to do that beforehand. If you use the Execute mode, you can do that e.g. via installing a universal package containing those artifacts,  including them in your pipeline artifacts, etc. 
