Test results will be published to Azure Pipelines via the NUnit 3 format. The result always has one test suite and can have one or more test cases. Every test page in FitNesse translates to a test case. If everything passes, you will see something like this in the results:
![](images/test-results-all-passed.png)
Click `Outcome` (where you see `Aborted (+1)`) and then `Clear` to show all results instead of only the failed and aborted ones. You will then see the list of all tests that have ran. Select the suite entry to show some more details, and then select the Attachments tab, You should then see three files: `fitnesse.xml` (the test results that FitNesse returned), `DetailedResults.html` (the viewable results) and `results_nunit.xml` (the results converted to NUnit 3 that were used to populate the page in Azure Pipelines).
![](images/test-results-with-attachments.png)
Select `DetailedResults.html` and then `Download`. The file will be downloaded to your standard Downloads folder. Then open it to view all ran FitNesse tests:
![](images/detailed-results.png)
