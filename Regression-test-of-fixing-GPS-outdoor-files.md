
Usage: ./regr-gps.sh [options]  

Options:  
* --version <ver>      Use jar at ./jars/fit-fix-<ver>.jar  
* --jar <path>         Use explicit jar path  
* --cases-dir <path>   Regression cases directory (default: ./regression/gps)  
* --bless              Create/update master.fit from current output  
* -h, --help           Show this help  

Case requirements per folder:  
* input.fit OR input.zip  
* master.fit (required unless --bless)  
* master-after.txt (required unless --bless)  
* master-log.txt (required unless --bless)  
* inputs.txt  
* conf.txt (optional)  
  If omitted, add correct values after 'save' command    

To create a test case from existing files:
1. Copy existing source.zip, *-log.txt, *-after.txt and *mergedJava.fit to case folder in regression folder.
2. Rename to input.zip, master-log.txt, master-after.txt, master.fit
3. Update inputs.txt with commands  
   If empty row, enter is pressed.  
   Remember to fill in all keystrokes, also y, n or enter  
4. Goto folder cd ../dev/peho-fit-tools/
5. Run ./regr-gps.sh --version 2.30  
OR ../dev/peho-fit-tools/regr-gps.sh --version 2.31