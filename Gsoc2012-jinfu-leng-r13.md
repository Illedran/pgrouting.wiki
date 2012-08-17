* Initial Plan for project

Integrate a new shortest path algorithm (mild_two_q) to pgRouting.
* Plan as modified with Mentor

No significant modification.
*  Actual accomplishments

Integrated the mild_two_q algorithm to pgRouting, and developed a tester for evaluating the performance.
* Where the source code is?

** Mild_Two_Q Algorithm [https://github.com/pgRouting/pgrouting/tree/gsoc-two_q](https://github.com/pgRouting/pgrouting/tree/gsoc-two_q)

** Tester [https://github.com/jinfu-leng/RoutingTester](https://github.com/jinfu-leng/RoutingTester)
# How to build and install it?
The mild_two_q algorithm is integrated to pgRouting, and it will come with the installation of pgRouting.

Function with parameters
shortest_path( sql text,
                   source_id integer,
                   target_id integer,
                   directed boolean,
                   has_reverse_cost boolean )
Example
SELECT * FROM shortest_path('
                SELECT gid as id,
                         source::integer,
                         target::integer,
                         length::double precision as cost
                        FROM ways',
                5700, 6733, false, false);
6. How to compile and run your tester, state if it is working or not.
7. Known issues
8. Future ideas for this code if someone had time to work on it more
9. What worked well and not so well for you during GSoC
10. If you did this again, what would you like to see done differently