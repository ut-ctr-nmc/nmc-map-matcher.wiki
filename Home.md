The NMC Map Matcher is designed to take a set of georeference points, such as GTFS, GPS tracks, etc., and project them to an underlying node-link representation of a transportation network. The algorithm maintains multiple candidate paths, which turns out to be very effective in dealing with a variety of ambiguities in the mapping.

Please use the Sidebar to navigate to the page of your choice.

This documentation is preliminary and will be updated soon.  Meanwhile, a number of comments are provided from within the source code that may be of help.

## Usage Notes
This code had originally been written to support research activities within the Network Modeling Center.  The two georeference track input formats we've used have been GTFS and GDB-formatted GPS tracks (with limited functionality in terms of how routes are addressed and reused; see source code comments for more information on what these limitations are).  Meanwhile, the underlying node-link map format is a subset of a PostgreSQL database defined according to the [VISTA](http://vistatransport.com/) DTA mesosimulator.  The subset definition is provided in [vista-def.sql](https://github.com/ut-ctr-nmc/nmc-map-matcher/blob/master/vista-def.sql).  Meanwhile, the output formats are a mix of CSV files and VISTA database tables.

It is fully anticipated that this code would be more useful if the input and output formats are made to be more general.  For example, the input underlying map can be a couple of CSV files; same with the output.  From an architectural perspective, it is important for there to be a well-defined interface for extending the code to accept and output any format.  This and a number of other issues are on the "TO DO" list, and I welcome opportunities to collaborate to make this happen.