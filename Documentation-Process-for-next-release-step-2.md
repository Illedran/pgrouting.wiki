## English documentation for the next release 

  * The documentation is written using [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html) 

## src/<function>/doc/index.rst
    ..
    ****************************************************************************
    pgRouting Manual
    Copyright(c) pgRouting Contributors

    This documentation is licensed under a Creative Commons Attribution-Share
    Alike 3.0 License: http://creativecommons.org/licenses/by-sa/3.0/
    ****************************************************************************

    .. _convenience_functions:

    Convenience Functions
    ===============================================================================

    The following functions are general purpose convenience functions that might
    be useful when building a larger application or handling input from say an
    Ajax handler.

    -  :ref:`pgr_point_to_edgenode` - convert a point geometry to a ``vertex_id`` based on closest edge.
    -  :ref:`pgr_flip_edges` - flip the edges in an array of geometries so the connect end to end.
    -  :ref:`pgr_text_to_points` - convert a string of ``x,y;x,y;...`` locations into point geometries.
    -  :ref:`pgr_points_to_vids` - convert an array of point geometries into vertex ids.

   .. toctree::
   :hidden:

   pgr_pointToEdgeNode - convert a point geometry to a ``vertex_id`` based on closest edge. <point_to_edgenode>
    pgr_flipEdges - flip the edges in an array of geometries so the connect end to end. <flip_edges>
    pgr_textToPoints - convert a string of ``x,y;x,y;...`` locations into point geometries. <text_to_points>


## New function's Documentation files.

  * A Developer will create documentation of a "new function"

  * A Developer will modify documentation of a "modified function" maybe because of changes in the functionality
  * User's and translators findings of typos and grammar are posted on [Issue 200] (https://github.com/pgRouting/pgrouting/issues/200)
  * An English reviewer will modify documentation for typos or grammar findings.



## Steps Details
* Current Translations [[Documentation Process for next release step 1]]
* English Documentation [[Documentation Process for next release step 2]]
* Preparing for Next release candidate [[Documentation Process for next release step 3]]
* [[Translation Process]]
* Preparing for Next release  [[Documentation Process for next release step 4]]

# Links
* [[Documentation Process for next release]]
* [[pgRouting Release Process Checklist|pgRouting-Release-Process-Checklist]]
* [[Translation Process]]
* [pgRouting Wiki](https://github.com/pgRouting/pgrouting/wiki)