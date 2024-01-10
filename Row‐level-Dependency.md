The database is deeply [intertwingled](https://en.wikipedia.org/wiki/Intertwingularity), and there are many different reasons why one row cannot exist without another row, aka a row *depends* on another row.  Dependencies can be categorized in various *dimensions*, this document describes them.

I. Dependency Type: Data (Referential) vs Meta (Database Object-based)
----------------------------------------------------------------------

Referential dependencies occur between "normal" data rows, rows that exist in tables.  A row can depend on another row because its table [foreign keys](https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-FK) to another tables (or, technically, another row in the same table).  A row in a commit cannot be checked out unless all rows that it foreign-keys to already exist.

Meta dependencies occur between database objects represented by rows in the meta system catalog.  For example, a *column* depends on the *table* it is in and the column's *type*, all three of which are PostgreSQL database objects.  Database object have a corresponding row in their respective views in the meta system catalog.  Their dependencies are enforced by PostgreSQL's internal object system.

II. Relation-level Graph:  Acyclic vs Cyclical
----------------------------------------------

It would be nice if the database was acyclic, and you could do a topological sort of all depedencies at the relation-level.  However, both data and database objects can potentially contain cyclical dependencies:  A table can foreign-key to another table that foreign-keys back to it, and e.g. a row in meta.function can depend on a row in meta.view and visa versa.

Sometimes a commit is acyclic at the relational level, for example when it only contains data rows and the data's schema is acyclic.  When it is, we can manage dependencies categorically, at the relation level.  Other times, they are not and dependencies must be analyzed at the row level.

We could simply say that all dependencies are row-level dependencies, but acyclic commits will actually be quite common, and this can be determined by simply looking at graph topology of the commit rows' schema.  When a commit is acyclic at the relation-level, this is a lot faster and simpler to handle.

### a) Acyclic

Dependencies are acyclic at the relation level when for example it contains only rows in an acyclic schema.  When the schema is acyclic, honoring dependencies is simple because for example we just create all the "order" rows before creating all the "order_line" rows, categorically, and it doesn't matter what order the "order" rows are created in, as long as they're before "order_lines".

To handle these, pg_delta (for now) performs a [topological sort](https://en.wikipedia.org/wiki/Topological_sorting) of the foreign-key relationships between between all tables that contain rows in the commit.  When one table foreign-keys to another table, this indicates a dependency in the graph topology of the commit.  The topological sort identifies the order in which rows must be created, in order to honor referential integrity.

### b) Cyclical

when two tables foreign key to each other, it makes a *cycle*, which means no topological order exists at the relation level:  Either table could depend on a row in the other table.  In this case, dependencies must be analyzed at the row-level rather than the relation level.  This is significantly slower because the topological graph contains *rows* rather than *relations*.


III. Dependency Location: Internal, External, Untracked
-------------------------------------------------------

### a) Internal

When a row depends on another row *in the same repository*, it is an "internal" dependency.  To honor internal dependencies, rows simply must be created in an order that honors dependencies.  How they're handled depends on whether or not the dependencies are cyclical at the table level, but regardless, internal dependencies are fully satisfied with the contents of the commit.

### b) External

When a row depends on another row *in a different repository*, it creates a repository-level dependency.  The external repository must be checked out in a state that satisfies this repository's dependencies.


### c) Untracked

When a row depends on another row that is *not in any repository*, the commit needs to be flagged as "dirty" in some sense, or simply rejected.