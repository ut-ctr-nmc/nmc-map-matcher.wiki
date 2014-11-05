This module allows one to see whether the Path Match operation was successful and can point to places where fixes need to be made.  A path match file output must be obtained first from the Path Match module.  Then, a report is outputted when the Problem Report module is run.  This example shows how to run the Problem Report module and redirect the output to a CSV file.

```bash
python problem_report.py db_server network user password gtfs_path path_match.csv > problem_report.csv
```

The output CSV file can then be read into Microsoft Excel or Google Fusion Tables and analyzed.

## Output
The problem report contains these columns:

* **shapeID, shapeSeq, linkIDlinkDist:** As they are in the Path Match module output.
* **problemCode:** Identifies any observed problems in the Path Match file.  Codes are as follows:
    * **0:** No problem detected.
    * **1:** Path restart: No series of links was found in the VISTA network to connect the previous GTFS shape point to the current one.  Perhaps there are missing links in the VISTA network.
    * **2:** The GTFS shape point had been matched perpendicularly to a VISTA link, but its distance from the link is suspiciously far.  Perhaps the VISTA link is not close enough, or the multi-segment support needs to be added.  Regardless, check to see if the VISTA link is the desired one.
    * **3:** The GTFS shape point had been matched to the endpoint of a VISTA link, but its distance is suspiciously far.  Perhaps there are missing links in the VISTA network.  Even so, check to see if the VISTA link is the desired one.
* **gtfsLat, gtfsLng:** GPS coordinates (in decimal format) for the GTFS shape point
* **vistaLat, vistaLng:** GPS coordinates for the corresponding VISTA point

## Visualization
Analysis of problems can be greatly helped by importing the problem report into Google Fusion Tables.  From there, it is possible to draw GPS points on a Google Map, draw points that are styled according to problem codes, compare GTFS shape GPS point positions to corresponding VISTA point positions, and to filter to desired shape IDs.

At a future time, this would be a good spot to describe how to do this.

After importing the CSV file, it is helpful to merge the table with a table the alters the map glyphs according to problem code.  A small, separate Google Fusion Table can support this; let's call it "GPS Problem Lookup".  You will need to merge your table with this "GPS Problem Lookup" table and then set up the map in your new merged table to draw glyphs based on the marker table.  You can configure it so that green points signify good points, other colored points represent suspiciously large distances, and large red markers signify restarts.  The positions of these may be compared side-by-side with a network link visualization of the underlying map to figure out if nearby links are missing, etc.

A few caveats in using Google Fusion Tables:

* The ability to import problem report CSV files that correspond with an entire Austin area GTFS set is hit-and-miss.  Sometimes the operations complete and sometimes they do not.  If they do complete, they still take a long time to run.  Better performance can be had if the CSV file that is imported is first slimmed down by removing all Shape IDs that are not needed.
* Evidently because of UT Austin's deal with Google, Google Fusion Tables may not be used under a @utexas.edu GMail account.  It works fine, however, under a free GMail account.
* When defining column location data types, it is best to use the feature that allows a pair to be defined.  Watch out, though, to make sure that the secondary column defined for each pair is the correct column.
* Google Fusion Tables is beta software, and sometimes the table or map displays don't conveniently refresh.

## Internal Settings
There are a couple of hard-coded settings at the start of the problem_report.py file.

* **PERP_DIST:** Maximum allowed distance in ft from a VISTA link for a good perpendicular match.  (Default: 300 ft)
* **NONPERP_DIST:** Maximum allowed distance in ft from a VISTA link for a good non-perpendicular match.  (Default: 150 ft)