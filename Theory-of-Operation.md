The theory of operation will be briefly described via an example workflow.

Example: one already has a node-link network (referred as the "underlying topology") that covers the geographic area that is to be used in some kind of simulation or planning application.  One obtains a GTFS set from the region's transit agency for a particular recorded day.  The Path Match module is run to attempt to map the GTFS set to the underlying topology.  A Problem Report is then made to see where faults exist within either the network (e.g. missing links) or the GTFS set (e.g. insufficient shape GPS points).  Fixes are manually applied to the network based on what the Problem Report points to.  Path Refine is run to reroute with the fixes in place, and if hint points are needed to make a fix, such as making up for missing points in the GTFS set, then Path Refine performs rerouting according to the hints.  Then, Transit GTFS produces a series of files that are imported into a transit traffic simulator (etc.)

This workflow roughly follows this diagram:

![Map matching workflow diagram](https://github.com/ut-ctr-nmc/nmc-map-matcher/blob/dev/docs/map-matching-workflow.png)

Specifically:
* In the "Initial match" stage, one runs Path Match using GTFS shapes and underlying topology as inputs, and then runs a Problem Report.
* In the "Fix underlying topology" stage, one uses one's own tools or something like Google Fusion Tables to evaluate the problem report and to apply any necessary repairs to the underlying topology.
* In the "Refine matches" stage, one runs Path Refine to get the final working geolocation mappings to the underlying topology, and ultimately cranks out the final product, such as the output from Transit GTFS.

This is an example of a Path Match, Problem Report, Path Refine, and Transit GTFS workflow in a Linux shell.  The code is currently set up to retrieve the underlying node-link roadway network representation from a database defined by the [vista-def.sql](https://github.com/ut-ctr-nmc/nmc-map-matcher/blob/master/vista-def.sql) file.

```bash
# Perform initial path match:
python path_match.py mydbserver my_network my_user my_password ~/my_gtfs > ~/path_match.csv

# Generate a problem report:
python problem_report.py mydbserver my_network my_user my_password ~/my_gtfs ~/path_match.csv > ~/report.csv
# Take the report.csv file and look at it in Google Fusion Table or Microsoft Excel.

# Make fixes to the database and create a hints.csv file.  Then, rerun to find the fixes and apply optional hints:
python path_refine.py mydbserver my_network my_user my_password ~/my_gtfs ~/path_match.csv ~/hints.csv > ~/new_path_match.csv

# Check again for problems:
python problem_report.py mydbserver my_network my_user my_password ~/my_gtfs ~/new_path_match.csv > ~/report.csv

# Create traffic simulator output files:
python transit_gtfs.py mydbserver my_network my_user my_password ~/my_gtfs ~/new_path_match.csv -t 06:00:00
```