# FitNesseConfigure

The table below shows the available parameters.

Parameter	| Description	| Default
---|---|---
Package Folder	|The folder that contains additional NuGet packages to be installed. Deprecated.|.
Target Folder	|Data folder for FitNesse, where wiki and fixture folders are created|.
Desired port	|Port to run the FitNesse instance on|9123
SLIM Port	|First port to run the SLIM server on|9085
SLIM Pool Size	|Pool size for SLIM (starts from SLIM Port)|5
SLIM timeout	|Timeout for the SLIM server (seconds)|30
Cleanup Target	|Clear data folder before copying in package data|true
Unblock Ports	|Open firewall for incoming traffic on the FitNesse/FitSharp ports|false

* Package Folder provides a mechanism to be able to use NuGet packages to distribute FitNesse test suites and fixtures. However, with the introduction of universal packages in Azure DevOps, a much easier approach is now available, so this mechanism has been deprecated, and may be removed in a future version. 
* If you want to unblock the firewall ports, you need to ensure that the process running the agent has sufficient rights