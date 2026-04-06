
Example  
java -jar ./jars/fit-fix-2.30.jar "Bydalen"  
java -jar jars/fit-fix-2.27.jar "Bruksvallarna-Andersborg+ ToR" 8 "2026-03-09-10-40-18-XC Classic Ski-17.1km-1.37.38h-garmin-e2pro-v26.03-renamed.zip"  

  Primary path tried : (empty)  
  Fallbacks tried in : /home/hoglund/Downloads/  
    - aaa.zip  
    - aaa.fit  
**********************

Usage: <program> <profileNameSuffix> [timeOffsetMin] [inputFile] [extraFile] [command [commandArgs...]]  

*   profileNameSuffix  Profile name suffix string (default: "gym jobbet").  
*   timeOffsetMin      Time offset in whole minutes (default: 2).  
*   inputFile          Path to the primary input file (e.g. aaa.zip or aaa.fit).  
                       Falls back to aaa.zip / aaa.fit in the working directory.  
*   extraFile          Path to the secondary file (e.g. bbb.zip / bbb.fit / bbb.txt).  
                     Falls back to bbb.zip / bbb.fit / bbb.txt in the working directory.  
*   command            Optional command to run. Supported values:  
                       corr <distCorrection>  - distance start correction (integer metres).  
                       wkt  <startStep> <newWktName>  - workout merge/rename.  

Alternatively, place a conf.txt file in the working directory or a parent directory.  
Supported conf.txt keys: filePathPrefix, inputFilePath, extraFilename,  
  profileNameSuffix, timeOffsetMin, command, startWithWktStep, newWktName,  
  C2FitFileDistanceStartCorrection, useManualC2SyncSeconds,  
  c2SyncSecondsC2File, c2SyncSecondsLapDistCalc, hoursToAdd.  
