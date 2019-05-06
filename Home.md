# Introduction to FitNesseRun
FitNesseRun is an Azure Pipelines task to enable integration of [FitNesse](http://fitnesse.org) test runs in your pipelines. This extension contains two tasks: 
* [FitNesseConfigure](FitNesseConfigure) takes care of configuring FitNesse by generating the required configuration file based on parameters
* [FitNesseRun](FitNesseRun) allows you to run a FitNesse test or suite on an existing FitNesse wiki (Call mode), or by executing an instance of FitNesse on the agent (Execute mode). The [Test Specification](Test-Specification) for both modes follows the standard FitNesse convention, with an extension to specify whether to run as a suite if required. The result is transformed into an NUnit 3 file, which can be published into Azure DevOps via a `Publish Test Results` task.

The tasks don’t take care of deploying FitNesse itself, the Wiki pages, or the fixtures for FitNesse, so [you need to do that beforehand](Preparing-for-a-test-run). See the [example](Example-Execute-Pipeline) on how that looks in Azure Pipelines.

There are [two versions of this task](Task-Versions): Stable (V0) and Development (V1); both should work reliably. 

Some more details about the [source code structure](Source-Code-Folder-Structure) and the [scripting convention](PowerShell-script-conventions) are available as well. 