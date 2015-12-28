The NMC Map Matcher is designed to take a set of georeference points, such as GTFS, GPS tracks, etc., and project them to an underlying node-link representation of a transportation network. The algorithm maintains multiple candidate paths, which turns out to be very effective in dealing with a variety of ambiguities in the mapping.

Please use the Sidebar to navigate to the page of your choice.

This documentation continues to be updated.  Also, a number of comments are provided from within the source code that may be of help.

## Usage Notes
This code had been written to support research activities within the Network Modeling Center, and continues to be an active resource for NMC activities.  The two georeference track input formats we've used have been GTFS and GDB-formatted GPS tracks (with limited functionality in terms of how routes are addressed and reused; see source code comments for more information on what these limitations are).  Meanwhile, the underlying node-link map format is a subset of a PostgreSQL database defined according to the [VISTA](http://vistatransport.com/) DTA mesosimulator.  The subset definition is provided in [vista-def.sql](https://github.com/ut-ctr-nmc/nmc-map-matcher/blob/master/vista-def.sql).  Meanwhile, the output formats are a mix of CSV files and VISTA database tables.  Much of the documentation and code refer to node-link roadway network representations as "VISTA networks". Because of the way the source code formats names, they're expected to be named as <tt>user_network</tt>, but this behavior can be altered and won't last much longer.

It is fully anticipated that this code would be more useful if the input and output formats are made to be more general.  For example, the input underlying map can be a couple of CSV files; same with the output.  From an architectural perspective, it is important for there to be a well-defined interface for extending the code to accept and output any format.  This and a number of other issues are on the "TO DO" list, and I welcome opportunities to collaborate to make this happen.

## Installation Notes
This project appears in the TRB Annual Meeting 2015 program as a "practice-ready" paper. While this project contains functioning code, be advised that it isn't quite finished (see Development Roadmap below) and until some further improvements are made, it may require some programming or database work to interface for your particular application.  The quickest way to get the code running on your computer is to do the following:

1. Download and install [Python 2](https://www.python.org/downloads/) (the latest version as of Jan. 2015 is Python 2.7.9)
1. You may need to install the [Psycopg library](http://initd.org/psycopg/) if you want to use the current database importer. Otherwise you will need to provide your own data importer for your underlying network topology, or wait until this is completed and included in this project.
1. If you don't want to deal with Git, you can download this project as a ZIP file (available from the GitHub main project page).
1. Follow the examples in the wiki pages on "[Theory of Operation](https://github.com/ut-ctr-nmc/nmc-map-matcher/wiki/Theory-of-Operation)" and so forth.

## Development Roadmap
This section contains a description of the branches and steps that are planned for future development. The branches include:
* **master:** Contains baseline functioning code. Unless otherwise noted, the documentation pertains to the functionality filed under the master branch.
* **dev:** The working area for current development efforts. Efforts underway include fixing the the bus stop location  disambiguator, enabling the analysis of link curvature, code accelerations, and a simple sample. This code is not functioning because it is under development.
* **dev-multistops:** Contains recent development efforts that were needed to allow shared stops within bus stop matching to be assigned to the same link among all bus trips. (In particular, most activity is in transit_gtfs.py). The code runs, but the bus stop location disambiguator still needs work because it doesn't disambiguate in as many places as it needs to. This branch had recently been merged into the dev branch and will be deleted soon once the changes are merged into the master branch.
* **ver_1_1-dev:** The main activity of this branch has been to reorganize the code and add an advanced set of command line parameters and import/export filter interfaces that allow any file format to be used for underlying topology, georeferenced data, and output. One of the underlying topology formats that is slated to be supported is the use of OpenStreetMap XML data. More samples will be added to the project. After the contents of dev are merged into master, the functionality from this branch will be added to the current development branch. (A simple merge won't be possible because a lot had changed since this branch was last worked on).
* **arcgiscsv:** This branch is used to support a CSV format of georeferenced data that came from an ArcGIS export. This functionality will be added to the current development branch when the changes in the ver_1_1-dev branch are put into place, and this branch will then be deleted.

As outlined in the list of branches above, the roadmap ahead is to:

1. Complete the functionality currently being worked on in the dev branch.
1. Update the relevant documentation.
1. Merge the dev branch into master.
1. Delete the dev-multistops branch.
1. Add the functionality within ver_1_1-dev to the dev branch.
1. Add the functionality in the arcgiscsv branch to the dev branch.
1. Update the relevant documentation.
1. Merge the dev branch into master.
1. Delete the ver_1_1-dev and arcgiscsv branches.

Further on, it will make sense to look at the addition of a user interface, support for more formats, and porting to a faster language.