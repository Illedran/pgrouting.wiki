## English documentation for the next release 

  * The documentation is written using [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html) 

## src/\<section\>/doc/index.rst

The following is a guideline of the structure for the index.rst files specially when a section has more than 1 function to be included. (including an example for the links).

You can copy/paste an change things acordingly.

    ..
    ****************************************************************************
    pgRouting Manual
    Copyright(c) pgRouting Contributors

    This documentation is licensed under a Creative Commons Attribution-Share
    Alike 3.0 License: http://creativecommons.org/licenses/by-sa/3.0/
    ****************************************************************************

    .. _section_functions:

    section Functions
    ===============================================================================

    General description of the section, may include:
    short overview or description of the algorithm
    A brief description of what are the feature and benefits of this algorithm.
    Why I might want to use it over one of the other ones.
    High level of how the algorithm works
    what are the inputs (high-level concepts)
    what can be expected as results.(high-level concepts)
 
    -  :ref:`pgr_function` - <One line description>.
    -  :ref:`pgr_textToPoints` - convert a string of ``x,y;x,y;...`` locations into point geometries. 

    .. toctree::
         :hidden:

        pgr_function name - <Same One line description>. <rst file name>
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