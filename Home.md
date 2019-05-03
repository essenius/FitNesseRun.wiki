# Introduction to FitNesseRun
FitNesseRun is an Azure Pipelines task to enable integration of [FitNesse](http://fitnesse.org) test runs in your pipelines. This extension contains two tasks: 
* [FitNesseConfigure](https://github.com/essenius/FitNesseRun/wiki/FitNesseConfigure) takes care of configuring FitNesse by generating the required configuration file based on parameters
* [FitNesseRun](https://github.com/essenius/FitNesseRun/wiki/FitNesseRun) allows you to run a FitNesse test or suite on an existing FitNesse wiki (Call mode), or by executing an instance of FitNesse on the agent (Execute mode). The result is transformed into an NUnit 3 file, which can be published into Azure DevOps via a Publish Test Results task.

The tasks don’t take care of deploying FitNesse itself, the Wiki pages, or the fixtures for FitNesse, so you need to do that beforehand. If you use the Execute mode, you can do that e.g. via installing universal packages containing those artifacts,  including them in your pipeline artifacts, etc. If you use Call mode to a remote FitNesse instance, you need some kind of remote copy facility to update the test cases and fixtures.

There are two versions of this task: version 0 and version 1. Version 0 was the pre-release that relied on a special kind of NuGet packages with a publication convention to distribute the FitNesse fixtures and test pages. With the release of universal packages in Azure Artifacts, the task could be considerably simplified, and that has resulted in Version 1. 

I also took the opportunity to simplify the folder structure by merging the data folder and the fixtures folder, as all pre-release tests showed that this was an unnecessary complication. 

Version 1 made the use of FitSharp optional, so it can also be used to test with Java based fixtures. If the task cannot find FitSharp under the data folder somewhere, it will not configure FitNesse for FitSharp. 

I am leaving in Version 0 for now, to give users time to migrate.
