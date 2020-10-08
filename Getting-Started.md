## 1. Connect to GitHub and creating a new branch.

I actually downloaded the GitHub app and connected to the repo that way (optional).
https://desktop.github.com/

File -> Clone a Repository -> URL tab -> 

URL = https://github.com/jdyelle/TCA-ROC

Local Path = **[LocalPath]**




## 2. Load

Open up the **[LocalPath]** solution in your IDE of choice.

There should be 3 projects: ConsoleApp1, ODL.Common, OpenDataLoader




## 3. Hide Non-Working Parts

Find the IngestBase file and comment out the first two lines in the StartLoading method. 

aka 

`//CreateDatabaseTable();`

`//this.PreviouslyLoadedRecords = PopulatePreviouslyLoadedRecords();`

`return LoadRecordsFromFile();`




## 4. Download test data

A currently implemented way to test would be to first download the teacher evaluations for a year from the NY site.
 
https://data.nysed.gov/downloads.php

https://data.nysed.gov/files/eval/15-16/NYSTATE_EVAL_2016.zip




## 5. Build and debug

The startup project should be the OpenDataLoader, which should be a UI referred to hereafter as Jeremy's User Control Interface (JUCI), and a form should popup.


![](https://drive.google.com/file/d/1g72Vle4YBrirHv1AbWDHcjIss-sqkU_7/view?usp=sharing)


In JUCI, there are a bunch of fields. Go ahead and click the browse button to select the zip file (still zipped). 

From the "File Type" dropdown, select "NYS Teacher Evaluations"

Fill in all of the DB connection info (check Discord or ask Jeremy or Zach for the connection details).

Click "Load Selected File". 

The file should be processed and any breakpoints hit.