# Welcome to the peho-fit-tools wiki!

## Main modules
* [Indoor training analyzing](https://github.com/peterhighgrove/peho-fit-tools/wiki/Indoor-training) with merging of developer data and extra file data into Garmin Native fields. Also analyzes workout data by printing active and rest laps to console and into log file.<BR>
Module and long-form name: `fit-wkt-merge-analyze-2.30.jar`
Short form: `fit-wkt-2.30.jar `<BR>
* [Fixing GPS files](https://github.com/peterhighgrove/peho-fit-tools/wiki/Fixing-GPS) for common mistakes during longer activities, like forgetting to stop activity when paused or forgetting to start activity after pause.<BR>
`fit-fix-2.30.jar`
* [Renaming fit files](https://github.com/peterhighgrove/peho-fit-tools/wiki/Renaming-fit) based on fit file meta data to something like "2026-03-14-16-02-00-XC Classic Ski-9.4km-36.20min-garmin-e2pro-v26.04-renamed.fit".<BR>
`fit-ren-2.30.jar [zip|fit|zipfit] <folder> filterString`
## Script to streamline building
* [Build jars](https://github.com/peterhighgrove/peho-fit-tools/wiki/collect%E2%80%90jars), increase version no, shorten jar name and collect the jars to specific folders.<BR>
`collect-jars.sh <new version no>`
## Scripts to run regression tests on indoor workout files after they are built
* [Regression test of indoor workout files](https://github.com/peterhighgrove/peho-fit-tools/wiki/Regression-test-of-indoor-workout-files)<BR>
`regr-wkt.sh [all|s|ski|t|tread|e|ellipt] [<version>|--version <version>] --jar <path> --bless --debug --help|-h`
* [Regression test of fixing GPS outdoor files](https://github.com/peterhighgrove/peho-fit-tools/wiki/Regression-test-of-fixing-GPS-outdoor-files)<BR>
`regr-gps.sh [<version>|--version <version>] --jar <path> --cases-dir <path>  --bless --debug --help|-h`
## Scripts to analyzing files
* [Analyzing workout laps](https://github.com/peterhighgrove/peho-fit-tools/wiki/Analyzing-workout-laps) over many files grouped by activity<BR>
`collect-laps.sh searchString <folder>`
* [Analyzing workout laps](https://github.com/peterhighgrove/peho-fit-tools/wiki/Analyzing-workout-laps) over many files grouped by lap no<BR>
`collect-laps-grouped.sh searchString <folder>`
