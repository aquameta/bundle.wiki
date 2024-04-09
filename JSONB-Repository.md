Why JSONB?
----------

The old approach was to model the entire repository, track, stage and commit pipeline as relational data.  This worked surprisingly well and was for the most part fairly simple to build, but it has a drawback:  Performance.  Each commit contains rows, which contains fields, which reference blob literal values.  For each of these, a row has to be inserted into the database every time you track, stage and commit -- not just a row for every row in the commit, but a row for every field of every row in the commit.  A table that has 10 columns and 100 rows would need to insert 100 rows for every row, plus 100 x 10 = 1000 rows for every field.  This just doesn't scale.

So, I'm starting a new branch that handles things totally differently -- it uses a jsonb column called a *manifest* to save all this stuff, so that we don't have so many inserts.

A repository is still a table that has normal relational data in it.  However, each commit contains a `jsonb` *manifest* column, which contains all the details of the commit.  One big change is that a commit record is created *before* commit.  Even when we're tracking and staging rows, we're building up this jsonb object incrementally.  A commit simply renames the stage section of the manifest object to the commit section.  At least that's the idea.

