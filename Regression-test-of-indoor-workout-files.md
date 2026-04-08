
Usage: `./regr-wkt.sh {ski|s|tread|t|ellipt|e|all} [options]`

Sports:
*   `ski|s`       Run skierg case
*   `tread|t `    Run treadmill case
*   `ellipt|e`    Run elliptical case
*   `all`         Run all three cases

Options:
*   `--version <ver>`   Use `./jars/fit-wkt-<ver>.jar`  (also accepted as 2nd positional arg w/o --version)
*   `--jar <path>`      Use explicit jar path
*   `--bless`           Create/update master.fit and master-laps.txt from current output
*   `--debug`           Verbose output
*   `-h`, `--help`
