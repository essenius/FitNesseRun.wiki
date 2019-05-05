To allow for high code coverage, I put as much functionality as possible in functions, and leave the main code as small as possible. Typically, it's a matter of identifying whether the code is run by Pester, and calling a function `MainHelper` if not. This means that this `MainHelper` call is the only statement that cannot be covered by Pester.

I also create functions for everything that you might want to mock during unit testing. That includes things like executing external code, or interaction with the file system or operating system. I believe in clarity, so I tend to create functions that show their intent if it's not directly clear from the code, even if there is very little code in them. A good example is `RunningOnAgent`:

`function RunningOnAgent() { return !!$Env:AGENT_WORKFOLDER }`

Then the main part of the script becomes:

`if (RunningOnAgent) { MainHelper } else { Exit-WithError -Message "Not running on an agent. Exiting." }`

