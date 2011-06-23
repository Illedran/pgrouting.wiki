Core pgRouting function interfaces are confusing sometimes.
Also C/C++ code - it works quite well, but there might be issues.

What we can think about is:

* clean up C/C++ code, search for possible memory and performance problems
* better PL/pgSQL function names
* using specially prepared tables in schemas instead of passing SQL queries as text attributes