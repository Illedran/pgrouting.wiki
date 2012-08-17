### Initial Plan for project

Integrate a new shortest path algorithm (mild_two_q) to pgRouting.
### Plan as modified with Mentor

No significant modification.
###  Actual accomplishments

Integrated the mild_two_q algorithm to pgRouting, and developed a tester for evaluating the performance.
### Where the source code is?

* Mild_Two_Q Algorithm [https://github.com/pgRouting/pgrouting/tree/gsoc-two_q](https://github.com/pgRouting/pgrouting/tree/gsoc-two_q)

* Tester [https://github.com/jinfu-leng/RoutingTester](https://github.com/jinfu-leng/RoutingTester)

### How to install it?

The mild_two_q algorithm is integrated to pgRouting, and it will come with the installation of pgRouting.

### How to use it?

* Function with parameters

mild_two_q_shortest_path( sql text,
                   source_id integer,
                   target_id integer,
                   directed boolean,
                   has_reverse_cost boolean )
* Example

SELECT * FROM mild_two_q_shortest_path('
                SELECT gid as id,
                         source::integer,
                         target::integer,
                         length::double precision as cost
                        FROM ways',
                5700, 6733, false, false);

### How to compile and run your tester, state if it is working or not.

The tester is working.

* How to compile?

Open your terminal, go into the folder of the project, and then execute "make".

* How to use?

RoutingTester argument1[string] argument2[int] argument3[int]

argument1: the name of the database (you have to import the road network to your postgreSQL firstly)

argument2: the number of the randomly generated pairs

argument3: the number of executions for each pair

### Known issues

No, at present.

### Future ideas for this code if someone had time to work on it more

Do a complete evaluation.

### What worked well and not so well for you during GSoC

Finished the basic plan, and had very good communication with the mentors.

Should also participate the discussion on other issues in the community.