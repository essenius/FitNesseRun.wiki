# Introduction to FitNesseRun
FitNesseRun is an Azure Pipelines task to enable integration of [FitNesse](http://fitnesse.org) test runs in your pipelines. This extension contains two tasks: 
* [FitNesseConfigure](https://github.com/essenius/FitNesseRun/wiki/FitNesseConfigure) takes care of configuring FitNesse by generating the required configuration file based on parameters
* [FitNesseRun](https://github.com/essenius/FitNesseRun/wiki/FitNesseRun) allows you to run a FitNesse test or suite on an existing FitNesse wiki (Call mode), or by executing an instance of FitNesse on the agent (Execute mode). The result is transformed into an NUnit 3 file, which can be published into Azure DevOps via a Publish Test Results task.

The tasks don’t take care of deploying FitNesse itself, the Wiki pages, or the fixtures for FitNesse, so [https://github.com/essenius/FitNesseRun/wiki/Preparing-for-a-test-run](you need to do that beforehand). If you use the Execute mode, you can do that e.g. via installing universal packages containing those artifacts,  including them in your pipeline artifacts, etc. If you use Call mode to a remote FitNesse instance, you need some kind of remote copy facility to update the test cases and fixtures.

There are two versions of this task. One is the stable version (currently 0) and one is the development version (currently 1). If you want to use the features of the development version you can, but things may change along the way. My Definition of Done includes missing no more than 5 statements per source file in unit testing, which generally leads to a coverage of over 95%. This holds for both the stable version and the development version. 

Version 0 is the pre-release that relied on NuGet packages with a publication convention to distribute the FitNesse fixtures and test pages. With the release of universal packages in Azure Artifacts, the task could be considerably simplified, and that has resulted in Version 1. I also took the opportunity to simplify the folder structure by merging the data folder and the fixtures folder, as all pre-release tests showed that this was an unnecessary complication, especially on hosted agents. 

Version 1 made the use of FitSharp optional, so it can also be used to test with Java based fixtures. If the task cannot find FitSharp under the data folder somewhere, it will not configure FitNesse for FitSharp. 

