\<function\>.rst for the pgRouting functions are located on
* src/\<section\>/doc/\<function\>.rst
* src/\<section\>/doc/\<subdivision\>/\<function\>.rst  (when applicable)

The following is the standard of the structure for the \<function\>.rst files  (including examples for the links and or code).

You can copy/paste an change things acordingly.

    ..
    ****************************************************************************
    pgRouting Manual
    Copyright(c) pgRouting Contributors

    This documentation is licensed under a Creative Commons Attribution-Share
    Alike 3.0 License: http://creativecommons.org/licenses/by-sa/3.0/
    ****************************************************************************

    .. _pgr_function_name:

    pgr_functionName
    ===============================================================================

    .. index::
        single: pgr_functionName( list of [parameter type])
        module: <module name>

    Name
    ------------------------------------------------------------------------------

    ``pgr_functionName`` - <Same One line description as in index.rst>

    Description
    -----------------------------------------------------------------------------

    Description of the Function which may include:
    how to setup data for the inputs
    queries and variations
    expected results

    Synopsis
    ------------------------------------------------------------------------------

    .. code-block:: sql

        type pgr_functionName( list of: [parameter type])

    .. rubric:: Parameters

    The function accepts the following parameters:

    :parameter: ``type`` <One line description as in the examples bellow>.
    :point: ``geometry`` A point geometry object in the same SRID as ``edges``.
    :tol: ``float8`` The maximum search distance for an edge.

    The function returns:

      - ``type`` Description of the return value.

    :parameterName: ``type`` <One line description as in the examples bellow>.
    :point: ``geometry`` A point geometry object in the same SRID as ``edges``.
    :tol: ``float8`` The maximum search distance for an edge.

    .. warning::

    If no edge is within tol distance then return -1

    The ``edges`` table must have the following columns:

        * ``source``
        * ``target``
        * ``the_geom``

    .. rubric:: History

    * New in version 2.1.0


    Examples
    -----------------------------------------------------------------------------

    .. code-block:: sql

        select pgr_pointtoedgenode('edge_table', 'POINT(2 0)'::geometry, 0.02);
        pgr_pointtoedgenode
        -------------------
                         1
        (1 row)

    The example uses the :ref:`sampledata` network.

    See Also
    -----------------------------------------------------------------------------

    * :ref:`pgr_points_to_vids` - convert an array of point geometries into vertex ids.
    


## Links
* [[Documentation Process for next release step 2]]
* [[2.0 Development Guidelines and Standards]]