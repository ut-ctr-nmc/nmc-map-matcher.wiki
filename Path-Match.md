Path Match is run as the first step in using these utilities.  It takes VISTA database (node-link information as defined in [vista-def.sql](https://github.com/ut-ctr-nmc/nmc-map-matcher/blob/master/vista-def.sql) and GTFS file information as inputs and outputs path match results to the console.  In the usage example below, the output is redirected to a CSV file that is used for other modules.  An advantage of using the CSV format is that it can be viewed from within Microsoft Excel, Google Docs Spreadsheet, Google Data Fusion, etc. and also easily imported into other tools such as MATLAB.

```bash
python path_match.py db_server network user password gtfs_path > path_match.csv
```

The command-line parameters are as follows:
* <tt>db_server</tt>: Hostname or IP address of the server where the PostgreSQL database is hosted 
* <tt>network</tt>: The name of the database that holds the node-link representation of the underlying roadway network, or map, as specified in vista-def.sql. Also, _note that because of code in vista_network.py, the database must be called <tt>user_network</tt>_. This behavior will soon be removed.
* <tt>user</tt>: The database user name
* <tt>password</tt>: The database password
* <tt>gtfs_path</tt>: This is a path to the GTFS files in the local file system. (path_match.py only ends up reading the shapes.txt file).

Currently the module iterates through all shape IDs that are represented in the shapes.txt file in the GTFS set.  If it is necessary to iterate through fewer shape IDs, one can make a backup copy of shapes.txt and remove all undesired shape IDs with a text editor.  Or, in the `main()` function in path_match.py, add a list of desired shape IDs to the end of the call to `pathMatch()`.

## Output
The output is a CSV format to the console that may be redirected to a file.  The CSV headers for columns include the following:

* **shapeID:** The corresponding shape ID from the GTFS set.
* **shapeSeq:** The corresponding shape sequence number from the GTFS set.
* **shapeType:** If the shape point comes from the GTFS set, then this is 0.  If it comes from a hint, then this is 1.  All shapeType values coming from the Path Match module will be 0, since no hints are used yet.
* **linkID:** This is the corresponding matched link ID that was found in the VISTA network.
* **linkDist:** The straight-line distance (in feet) down the link from the link's origin that best corresponds with the related GTFS shape point.
* **totalDist:** The accumulated distance from the shape's path start in the VISTA network (in feet).
* **numLinksTrav:** The number of entries at the end of the CSV line for links traversed.  If there is a -1 value here, then that represents a restart, or a situation where the path matcher could not find a path from the previous shape GTFS point to the current point.  Causes of this may include situations where the VISTA network is missing necessary links to allow the routing to be successful.
* **linksTrav:** This may be 0 or more values that list all of the link origins that are traversed to get from the last point to the current point.  If there are 0 entries, then the previous shape point is on the same link as in the previous shape sequence.  (Note that the scheme here breaks away from a strict CSV format, where in this case there may be 0 entries under this column, or more entries that extend to columns beyond what's labeled in the header line).

Meanwhile, status messages and warnings are directed to stderr, which normally also appears on the console.  These are helpful for knowing the progress of the path-matching, as well as details on problems that are found.  These are a couple key error messages that you may see:

* `WARNING: No closest VISTA points were found for GTFS shape ##, sequence ##.`  No VISTA links lie near enough to the GTFS shape point to be detected.  This GTFS shape point will then be skipped.  This may indicate that a new link needs to be created within the VISTA network, or that the GTFS shape point is too far away from an existing VISTA link. An interesting side-effect of this is that if your underlying topology covers a subset of a greater region, and the GTFS or GPS trackpoints go outside of this subset, the path matches will only be recorded for matched links within the subset area.
* `WARNING: No VISTA paths were found for GTFS shape ##, sequence ##.`  No paths are found in the VISTA network to link from the previous VISTA point(s).   A restart is marked and the system picks up from the new GTFS shape point.  This may either indicate that a new link needs to be created from within the VISTA network, or the distance to the previous GTFS shape point is too far for a complete path to be traced.  A way to fix this latter problem is to add hint points and run the Path Refine module to help the path matcher choose a desired path. But actually for NMC work, it worked sufficiently well to not bother with hint points and to just use relaxed parameters during the refine stage (see the paper).

## Internal Settings
There are a few internal settings within the `pathMatch()` function in path_match.py that affect the speed and accuracy of the path matching.  These are the settings:

* **pointSearchRadius:** Radius (ft) to search from each GTFS shape point to perpendicular VISTA links.  (Default: 1000 ft)
* **pointSearchPrimary:** Radius (ft) to search from each GTFS shape point to VISTA link endpoints.  (Default: 350 ft)
* **pointSearchSecondary:** Radius (ft) to search from each VISTA proposed point to a previous VISTA point.  This is used in cases where a GTFS shape point may be far away, but the previously found VISTA point is nearby.  This can happen if a bus travels into, say, a parking lot, where no corresponding links exist in the VISTA network.  (Default: 200 ft)
* **limitLinearDist:** Maximum path distance (ft) allowed in finding paths from a previous VISTA point to a proposed VISTA point.  (Default: 3800 ft)
* **limitDirectDist:** Maximum radius (ft) from a previous VISTA point to a proposed VISTA point allowed in pathfinding.  (Default: 3500 ft)
* **limitDirectDistRev:** Radius (ft) to allow backtracking on an existing link during pathfinding.  This can happen if several VISTA points "pile up" on a VISTA link when a bus travels into areas not represented in the VISTA network, such as a parking lot.  (Default: 500 ft)
* **distanceFactor:** Cost multiplier for linear path distance, as though one walked along the completed path.  (Default: 1.0)
* **driftFactor:** Cost multiplier for distance from a GTFS point to its corresponding VISTA link.  This can be used to favor proposed VISTA points that are closer to GTFS shape points.  (Default: 1.5)
* **nonPerpPenalty:** Penalty multiplier for GTFS points that aren't perpendicular to VISTA links.  While endpoints of VISTA links may be considered as candidates for path-matching, VISTA links that are perpendicular to GTFS points are favored.  (Default: 1.5)
* **limitClosestPoints:** Number of close-proximity VISTA points that are considered for each GTFS point.  Those that are perpendicularly closest to existing VISTA links are prioritized first.  This directly affects the speed of pathfinding.  (Default: 12 points)
* **limitSimultaneousPaths:** Number of proposed paths to maintain during pathfinding stage.  This is prioritized according to the calculated match cost.  This also directly affects the speed of pathfinding.  (Default: 8 paths)
* **maxHops:** Maximum number of VISTA links to pursue in a path-finding operation.  This prevents the breadth-first pathfinder from getting too carried away.  (Default: 12 hops)

## Technical Details
### GTFS Input
The GTFS input for Path Match only consists of the shapes.txt file within a GTFS file set. Inside the shapes.txt file, only the "shape_id", "shape_pt_lat", "shape_pt_lon", and "shape_pt_sequence" CSV fields as defined in the GTFS specification are expected; the "shape_dist_traveled" field is ignored. This information may be pertinent if one wishes to represent one's own series of GPS coordinates as a GTFS shape rather than using a transit agency's GTFS file set, for example.

### Algorithm
![Path Match flowchart](http://www.academiken.com/assets/nmc-map-matcher/map-matching-path-match-flowchart.png)

The Path Match algorithm performs the following steps:

1. The GTFS shapes file is read and loaded into in-memory objects.
1. The VISTA network is read and a basic node-link structure is built in memory representing the entire network.
1. For each GTFS shape:
 1. Begin a new VISTA path.
 1. For each shape point in the GTFS shape:
    1. Find a set of proposed points along VISTA network links that are geographically close to the shape point.  In certain cases, also find points that are at the ends of nearby links to deal with path start and corner cases.
    1. For each path end from the previous shape point iteration and for each proposed point in the current iteration, find the shortest path through the VISTA network that connects each respective path end and proposed point together.
    1. Calculate costs for each path addition.
    1. Keep a set of the cheapest paths.
 1. Starting with the cheapest VISTA path, iterate backward to assemble together a VISTA path representing the GTFS shape file track.
1. Write out the path match CSV output.

## Future Work
These are areas that may need to be visited to improve the operation of Path Match.

* **Multi-segment links:** VISTA links that are analyzed from within the network are currently treated as straight lines from origin to destination.  However, VISTA links may be represented with multiple segments as provided in the LinkDetails table.  This may provide more accuracy for distances and scoring, and can help in situations where VISTA straight-line link representations are too far away from corresponding GTFS shape points.
* **Slowness:** The path-finding code in `Graph.walkPath()` is a simple breadth-first pathfinder that doesn't have a whole lot of stopping criteria yet.  So, it can iterate a lot.  Additionally, for each pair of GTFS shape points, potentially many closest points found along surrounding VISTA links are compared against each other without any filtering heuristics.  These end up causing slow execution, especially in places where there is a high concentration of VISTA links.  This can best be improved by changing the pathfinder to use a breadth-first scheme.  After that, further improvements may be made by considering heuristics that help select which proposed links and paths are worthwhile to analyze.
* **Include GPS points:** Currently to do work with the patch match output file, it is necessary to have the shapes.txt file in the GTFS set available so that GPS points can be cross-referenced.  If a "baseline" set of GPS points is maintained within the Path Match output, it is much easier to change the GTFS datasource (say, to another day) and also detect changes in the GTFS network.  This can make the task of keeping track of changes in the Path Refine module much easier.