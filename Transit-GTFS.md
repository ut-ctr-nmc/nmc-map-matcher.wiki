This module is responsible for dealing with GTFS bus stops for analyzing the results of the Path Match and other GTFS data and outputting files that can be imported into VISTA.  This is how it can be run:

```bash
python transit_gtfs.py dbServer network user password shapePath
    pathMatchFile -t refDateTime [-e endTime] {[-c serviceID]
    [-c serviceID] ...} [-u] [-p]
```

The command-line parameters are as follows:
* <tt>-t</tt>: The zero-reference time that all arrival time outputs are related to. (Note that there is no sense of day here.) Use the format HH:MM:SS.
* <tt>-e</tt>: The simulation and analysis duration in seconds (86400 by default). <tt>-t</tt> and <tt>-e</tt> filter stops that are considered for matching.
* <tt>-c</tt>: Restricts results to specific service IDs (default: none)
* <tt>-u</tt>: Excludes links upstream of the first valid stop from the public.bus_route_link.csv output
* <tt>-p</tt>: Outputs a problem report on the stop matches

Output files public.bus_route.csv, public.bus_route_link.csv, public.bus_stop.csv, public.bus_period.csv and public.bus_frequency.csv are written into the current directory.  The bulk of the analysis in this module is in mapping GTFS stop points to VISTA links.  To do this, a subset node-link graph is created from the VISTA links that are spelled out in the path match file, and GTFS stop points are mapped to this graph using a scheme very similar to the mapping that happens in the Path Match module.  This then allows stops to be directly applied to VISTA links.

A key thing to keep in mind is that when the subset node-link graph is created, only the longest contiguous VISTA path is considered, and other path sections are ignored.  It is for this reason that it is ideal to first resolve any restarts (e.g. discontinuities over the traversal of the underlying topology) before running the Transit GTFS module.

A relevant internal parameter is the DWELLTIME_DEFAULT value defined in transit_gtfs.py (default: 0).  The value assigned to this directly appears in the public.bus_route_link.csv file.  A future improvement may be to consider deriving dwell time from the GTFS stop time data, and making proper adjustments when there are attempts to match more than one stop to a VISTA link.

Messages you may see while running this module include:

* `WARNING: GTFS Trips file expected ## undefined shape IDs.`  This may occur while loading the GTFS trips file in cases where the GTFS shapes file had been sized down by removing unwanted shape IDs.  The GTFS trips that depend upon these missing shapes will therefore be ignored.
* `WARNING: GTFS Stop Times file expected ## undefined trip IDs.`  Same for GTFS stop times.
* `WARNING: For shape ID ## from seq. ## through ##, ##% of ## links will be used.`  This signifies that a subset of the VISTA path is analyzed because it contains at least one restart.
* `WARNING: ## stops have been matched for TripID ##, LinkID ##. Keeping Stop ##, Stop Seq ##.`  This happens if two or more stops are matched to a single VISTA link.  This is a problem because VISTA only allows one stop to be mapped per link and trip ID.  When there are multiple possibilities, the stop that is closest to the corresponding VISTA link is the one that is selected, which has yet to be seen if it is too arbitrary.  There is then one or more corresponding messages that read: `WARNING: Trip tripID ##, stopID ## stop seq. ## will not be in the bus_route_link file.`  A workaround for this is to break a link within VISTA into enough sections that accommodate all of the stops. Note that these warning messages only pertain to the mapping stage and don't reflect stops that had been ignored at earlier stages because of exclusion by valid time range.