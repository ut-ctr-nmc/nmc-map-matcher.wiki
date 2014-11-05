This module is intended to apply changes in a VISTA network and incorporate hints into the creation of routes through a VISTA network.  But currently, it only reevaluates points around a restart in VISTA network routing, and also at places that surround hint points.

```bash
python path_refine.py db_server network user password gtfs_path path_match.csv hints.csv > new_path_match.csv
```

The hints file parameter is optional.  When a hints file is used, however, it must contain these CSV columns:

* **route_id:** The bus route ID corresponding to that of the GTFS routes.txt file that is to receive these hints.  In the module, the GTFS shapes that use this route ID are identified and iterated.
* **hint_seq:** This number is used to keep the hints in order.  It may be any series of integers.
* **lat, lon:** The GPS coordinates (in decimal format) of the hint.

Hints may be used to make up for insufficiencies found in the GTFS shapefile or the VISTA network.  They can also be used to help reroute a transit path to model, say, a construction zone or street closure event.  Keep in mind, however, that all GTFS shape points in the shape file must be traversed.  Therefore, for the time being, to disable particular GTFS shape points, one must edit the GTFS shapes.txt file and remove those corresponding points before running the Path Refine module.

Create a hint by specifying the route number (as found in the GTFS routes.txt file), an incrementing hint sequence number, and desired GPS coordinates.  A resource that is helpful for obtaining GPS points is: [http://www.gps-coordinates.net/](http://www.gps-coordinates.net/).  Because of the eventual need to accommodate changing VISTA networks and changing GTFS shape files, it was decided that the Path Refine functionality needs to figure out on its own where the hints need to go in a VISTA path, rather than requiring GTFS shape file sequence numbers to be specified in the hint file.  When hints are evaluated, all GTFS shape points tied with previous VISTA point matches that are in proximity of each hint point are reevaluated.

Another form of invalidation is automatic reevaluation of VISTA points at either end of a restart.

The output of the Path Refine module is the same CSV format as in the Path Match module, except that some lines may have the "1" value in the shapeType column when hints are processed

## Internal Settings
The internal settings for the Path Refine module are mostly the same as in Path Refine; however, the maximum distances in pathfinding are extended.  These are other settings not covered in Path Match, found in file path_refine.py:

* **hintRefactorRadius:** Radius (ft) around each hint point to force reevaluation of VISTA path points.  The distance from a hint point to other hint points or intended GTFS shape points must be less than this setting; otherwise, no path will be found or hints may be skipped.  (Default: 1000 ft)
* **termRefactorRadius:** Radius (ft) to invalidate VISTA path points at either end of a restart and force reevaluation.  This is needed because of the possibility of erroneous VISTA points being generated when a link is missing from a VISTA network in an earlier Path Match module run.  (Default: 1000 ft)
* **limitHintClosest:** Number of hint closest VISTA path points and closest previous VISTA path points.  Since this number is small, it is best to carefully position hints close to desired VISTA links, leaving little room for ambiguity.  This parameter directly affects the speed of the hint point pathfinder.  (Default: 4)

Additionally, there are two other settings found at the top of PathEngine.py:

* **INSUFFICIENT_HINT_PENALTY:** The cost score to add to paths when a hint zone is exited and not all of the hints were traversed.  This happens if path evaluation enters the zone of a later hint while needing to first evaluate GTFS shape points.  (Default: 5000)
* **HINT_RESTART_PENALTY_MULT:** A multiplier for shape-to-shape restart evaluations that happen during the hint stage.  This is applied to a cost score if a VISTA path cannot be found between two GTFS shape points.  (Default: 2)

## Future Work
These are areas identified for improvement:

* It is intended that the existing VISTA path be "walked along" and basic heuristics to be applied to make sure that a path match file is accurately matched to a VISTA network.  If it is discovered that a VISTA network has changed, then the affected VISTA points can be automatically reevaluated.  The workaround fro this is to start over by rerunning the Path Match module.
* Currently, there is no convenient way to disable GTFS shape points other than editing the GTFS shapes.txt file and removing undesired points before running the Path Refine module.
* At the end of the evaluation of a GTFS shape, there is no check to ensure that all hints have been traversed.  As it is, if this happen, it signifies that one or more additional hint points should be placed within the hints file to assist the algorithm in determining the most desired and efficient ordering of GTFS shape points among hint points.
* It has yet to be determined what should happen to previously-found hint points that are in the path match input file, especially if those hints are no longer in the hints file.  Currently, these previously-found hint points are ignored.
* As in Path Match, the pathfinder can be sped up by moving to a breadth-first scheme.  (The same pathfinder code is used in both modules).
* The code can be reorganized to combine the Path Match and Path Refine functions.