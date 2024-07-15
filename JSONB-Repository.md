Why JSONB?
----------

The old approach was to model the entire repository, track, stage and commit pipeline as relational data.  This worked surprisingly well and was for the most part fairly simple to build, but it has a drawback:  Performance.  Each commit contains rows, which contains fields, which reference blob literal values.  For each of these, a row has to be inserted into the database every time you track, stage and commit -- not just a row for every row in the commit, but a row for every field of every row in the commit.  A table that has 10 columns and 100 rows would need to insert 100 rows for every row, plus 100 x 10 = 1000 rows for every field.  This just doesn't scale.

So, I'm starting a new branch that handles things totally differently -- it uses a jsonb column called a *manifest* to save all this stuff, so that we don't have so many inserts.

A repository is still a table that has normal relational data in it.  However, each commit contains a `jsonb` *manifest* column, which contains all the details of the commit.  One big change is that a commit record is created *before* commit.  Even when we're tracking and staging rows, we're building up this jsonb object incrementally.  A commit simply renames the stage section of the manifest object to the commit section.  At least that's the idea.

Commit Data Structure
---------------------
A JSOB commit is stored in the commit row's manifest column, and contains all information about the commit, except for commit_id and parent_commit_id, which are stored in the commit row's columns "id" and "parent_id".  It begins with a metadata section with keys:

- commit_time
- message
- author_name
- author_email

followed by the contents of the commit, an array of rows.  Each row object has keys:

### row_id

- schema_name
- relation_name
- pk_column_names[]
- pk_values[]

### column hashes

- "*column name*": "*field_value_hash*"
- e.g. "post_js": "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",

Example:

```json
{
    "commit_time": "2024-07-14 14:22:00",
    "message": "First commit",
    "author_name": "Joe User",
    "author_email" "joe@example.com",

    "contents": [
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
            "dep_sequence": 19,
            "columns": {
                "id":      "\\xf0e4c2f76c58916ec258f246851bea091d14d4247a2fc3e18694461b1816e13b",
                "name":    "\\xf0e4c2f76c58916ec258f246851bea091d14d4247a2fc3e18694461b1816e13b",
                "css":     "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",
                "post_js": "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",
                "help":    "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50"
            }
        },
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
            "dep_sequence": 2,
            "columns": {
                "id":      "\\xf0e4c2f76c58916ec258f246851bea091d14d4247a2fc3e18694461b1816e13b",
                "name":    "\\xf0e4c2f76c58916ec258f246851bea091d14d4247a2fc3e18694461b1816e13b",
                "css":     "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",
                "post_js": "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",
                "help":    "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50"
            }
        }
    ]
}
```


Repository Data Structure
-------------------------

...
