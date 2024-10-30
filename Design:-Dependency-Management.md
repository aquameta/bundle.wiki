This page discusses data dependencies management.

The database is deeply [intertwingled](https://en.wikipedia.org/wiki/Intertwingularity), and there are many different reasons why one row cannot exist without another, aka a row-level dependency.  Dependencies affect the order in which a commit's rows are checked out; without dependency tracking, a row that depends on another row could be checked out before the other, and the checkout would fail.

A commit's dependencies can be analyzed in four dimensions:  The row type (table-data vs meta-data), whether or not cycles exist at the relation-level, whether or not cycles exist at the row-level cycles, and whether or not dependencies reference rows outside the repository.

I. Dependency Type: Data (Referential) vs Meta (Database Object-based)
----------------------------------------------------------------------

### a) Data-level

Referential dependencies occur between "normal" data rows, rows that exist in tables.  A row can depend on another row because its table [foreign keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK) to another tables (or, technically, another row in the same table).  A row in a commit cannot be checked out unless all rows that it foreign-keys to already exist.

### b) Meta-level

Meta dependencies occur between database objects represented by rows in the meta system catalog.  For example, a *column* depends on the *table* it is in and the column's *type*, all three of which are PostgreSQL database objects.  Database object have a corresponding row in their respective views in the meta system catalog.  Their dependencies are enforced by PostgreSQL's internal object system.

PostgreSQL's [pg_depend](https://www.postgresql.org/docs/current/catalog-pg-depend.html) system catalog tracks meta-level depenencies.
- The `classid` and `refclassid` columns identifies the object types of the dependant and referenced objects, and these roughly correspond to the views in meta.catalog.  We need a precise matrix of how these map to each other.
- The `deptype` column identifies the *reason* for the dependency, for example `DEPENDENCY_NORMAL`, `DEPENDENCY_AUTO`, `DEPENDENCY_EXTENSION` etc as described [here](https://www.postgresql.org/docs/current/catalog-pg-depend.html).

The [pg_dump.c](https://doxygen.postgresql.org/pg__dump_8c_source.html) source code provides extensive insight into this space.

### c) Hybrid

In theory, we *could* say that every data row depends on the table that is in, its columns, types, etc.  As a conceptual model this would be very elegant because rather than having this hard seam between table data and meta data, we could just do a row-level topo sort on all rows and both schema and data would be created a workable order, because no rows would be inserted until the schema they depend on was created.

II. Categorical ("Relation-level") Cycles
-----------------------------------------

It would be nice if the database was acyclic, and you could do a topological sort of all depedencies at the category-level.  However, both table data and meta objects can potentially contain cyclical dependencies:  For table-data, a table can foreign-key to another table that foreign-keys back to it.  For meta-data, e.g. meta.functions can depend on the existence of meta.views, and visa versa.

However, depending on the contents of a commit, sometimes they can be acyclic at the relational level e.g. when a commit contains only data rows and the data's schema is acyclic.  When it is, we can manage dependencies categorically, at the relation level.  Other times, they are cyclical at the relation level, and dependencies must be analyzed at the row level.

We could simply say that all dependencies are row-level dependencies, but acyclic commits will actually be quite common, and this can be determined by simply looking at graph topology of commit's relations and whether it contains cycles.  When a commit is acyclic at the relation-level, this is a lot faster and simpler to handle.

### a) Acyclic

Dependencies are categorically acyclic when for example a commit contains only rows in an acyclic schema.  When the schema is acyclic, honoring dependencies is simple because for example we just create all the "order" rows before creating all the "order_line" rows, categorically, and it doesn't matter what order the "order" rows are created in, as long as they're before "order_lines".

To handle these, pg_delta (for now) performs a [topological sort](https://en.wikipedia.org/wiki/Topological_sorting) of the foreign-key relationships between between all tables that contain rows in the commit.  When one table foreign-keys to another table, this indicates a dependency in the graph topology of the commit.  The topological sort identifies the order in which rows must be created, in order to honor referential integrity.

Meta-rows can be acyclic at the relation level as well.  Schemas always come before tables, views, types, operators, etc.  Columns come after tables and types.  Foreign keys and constraints come after columns.  However there are exceptions, especially around functions and views.  We very much need a *matrix* of PostgreSQL object-types and whether or not it is categorically possible for them to generate a dependency on another object-type.  TBD.

Generally, the same approach can be applied for data rows and meta rows, just the source of the graph edges will be different.

### b) Cyclical

when two tables foreign key to each other, it makes a *cycle*, which means no topological order exists at the relation level:  Either table could depend on a row in the other table.  In this case, dependencies must be analyzed at the row-level rather than the relation level.  This is significantly slower because the topological graph contains *rows* rather than *relations*.

Performing a row-level topological sort means making a node for every row_id and an edge for every row that it depends on.  When the row is a table-data row, edges are determined by looking at the foreign keys of the row's table.  When the row is a meta row, its dependencies are expressed in the [pg_depend](https://www.postgresql.org/docs/current/catalog-pg-depend.html) view in PostgreSQL's pg_catalog.


III. Row-level Cycles
---------------------

When categorical cycles exist, dependencies have to be analyzed at the row level.

### a) Data cycles

PostgreSQL can contain cyclical dependencies even at the row-level.  When two tables foreign-key to each other, it is impossible to create a row-level cycle using only INSERT because both interdependencies would fail when the rows are being created.  However, two rows could be created in an independent state and then updated to depend on each other.  Also, it is possible to disable database constraints in order to create cyclical dependencies.

In this case, there are a few remaining options for table data rows:

#### Deferrable Foreign Keys

When foreign keys are created as [deferrable](), their constraints are not enforced until the transaction is committed.  In this case, they can simply be inserted in any order and as long as their constraints are satisfied at at the end of the transaction, the transaction will succeed.

#### Updates

If keys are not deferrable, we can potentially analyze the constraints and insert the interdependent rows in a state that does not violate constraints, and then once they are created, update them to match the rows in the commit.

#### Disabling Constraints

As a last-ditch effort, we can disable constraints on the database and just create the data as it exists in the commit.  This requires superuser privileges and assumes that the commit isn't corrupted, and could generally lead to all manner of mayhem and probably should be avoided.

### b) Meta cycles

Do they exist?  Are two database *objects* ever interdependent?  I suspect no, but haven't found much good information on this yet.

[this thread](https://www.postgresql.org/message-id/flat/AANLkTimFbgNB9wpbkULSxOdzPRAUgj8TjxYVfWmgfaaE%40mail.gmail.com#af887127a3c3b5a3e24758764484c050) dives into pg_depend extensively.

III. Dependency Location: Internal, External, Untracked
-------------------------------------------------------

### a) Internal

When a row depends on another row *in the same repository*, it is an "internal" dependency.  To honor internal dependencies, rows simply must be created in an order that honors dependencies.  How they're handled depends on whether or not the dependencies are cyclical at the table level, but regardless, internal dependencies are fully satisfied with the contents of the commit.

### b) External

When a row depends on another row *in a different repository*, it creates a repository-level dependency.  The external repository must be checked out in a state that satisfies this repository's dependencies.

### c) Untracked

When a row depends on another row that is *not in any repository*, the commit needs to be flagged as "dirty" in some sense, or simply rejected.