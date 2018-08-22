# Mantaining the association between ways and routes

## Structure of the tables

The attributes of routes, and the association between ways and routes, are mainained in two auxiliary tables, limited to route relations.  The first, **PREFIX_osm_shieldroute** is simply a table to list routes and retain their attributes. 

Column | Type | Meaning
-------|------|--------
relid | BIGINT PRIMARY KEY | The OSM ID of the relation, which is known to be **type=route**
route | TEXT | The value of the relation's **route=\*** tag
network | TEXT | The value of the relation's **network=\*** tag
ref | TEXT NOT NULL | The value of the relation's **ref=\*** tag, or the empty string if the tag is absent.

The second, **PREFIX_osm_shieldway**, tracks the members of route relations.

Column | Type | Meaning
-------|------|--------
relid | BIGINT | OSM ID of the route relation
idx | INT NOT NULL | Position of the way in the route relation
wayid | BIGINT | OSM ID of the member way
role | TEXT | Role of the member way

## Batch update to the tables

Maintaining these tables is a fairly simple bit of SQL, contained in the file, [shieldtables.sql.in](https://github.com/kennykb/osm-shields/blob/master/shieldtables.sql.in). This code uses a function, **osm_get_tag_value**, due to Phil! Gold, to retrieve tag values from the _tags_ arrays that are present in the slim tables.  They access only the slim tables, not the rendering tables like **PREFIX_osm_line**.

The SQL script takes only a few minutes to run on a continent-sized export, and therefore it appears entirely reasonable to maintain the auxiliary tables simply by running it after every update to the export from daily diffs. That workflow is what this implementation currently supports.

## Incremental update to the tables

Obviously, the method will not scale to a server that maintains a full planet using minutely diffs. This problem should not be insurmountable. There are a couple of alternatives:
1. A procedure that runs after **osmosis** and **osm2pgsql** (or whatever the updater uses), uses the same XML or OBF as input, and performs incremental updates based on its content.
2. Merge the maintenance of the shield tables into **osm2pgsql** itself. This would save the overhead of parsing the input data twice, since the necessary information would be right at hand.
3. _(Infeasible?)_ Update the shield tables in database triggers added to the slim tables. This approach would have the advantage of being independent of the import pipeline. Unfortunately, it also doesn't work, at least as far as @kennykb has been able to determine. Triggers coded to do this work for single updates performed in SQL code, but when tried with **osm2pgsql** running, leave deadlocked processes. Apparently, **osm2pgsql** locks the database in such a way that the trigger winds up waiting for the transaction that fired it to complete, and "the fool who waits for himself waits forever."

@kennykb could attempt the first approach, but is not yet facile enough with the **osm2pgsql** code to try the second. (Nor is he well enough versed in the project's politics to be able to assess whether such a change would ever be merged into the **osm2pgsql** main line.) Since there's no pressing need in the current application to maintain the entire planet or apply minutely updates, further development in this area is on hold.

