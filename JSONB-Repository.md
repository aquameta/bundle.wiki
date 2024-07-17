Why JSONB?
----------

The old approach was to model the entire repository, track, stage and commit pipeline as relational data.  This worked surprisingly well and was for the most part fairly simple to build, but it has a drawback:  Performance.  Each commit contains rows, which contains fields, which reference blob literal values.  For each of these, a row has to be inserted into the database every time you track, stage and commit -- not just a row for every row in the commit, but a row for every field of every row in the commit.  A table that has 10 columns and 100 rows would need to insert 100 rows for every row, plus 100 x 10 = 1000 rows for every field.  This just doesn't scale.

So, I'm starting a new branch that handles things totally differently -- it uses a jsonb column called a *manifest* to save all this stuff, so that we don't have so many inserts.

A repository is still a table that has normal relational data in it.  However, each commit contains a `jsonb` *manifest* column, which contains all the details of the commit.  One big change is that a commit record is created *before* commit.  Even when we're tracking and staging rows, we're building up this jsonb object incrementally.  A commit simply renames the stage section of the manifest object to the commit section.  At least that's the idea.


Row Life Cycle
--------------

Previously delta would create a `tracked_row_added` when a row was tracked, `stage_row_added` when a row was staged, and `commit_row` for each commit, plus rows for every field of every row.  The switch to JSON for performance means that the entire life cycle of a row from track to commit needs to be done within the commit's `jsonb` manifest, so that potentially thousands of rows can be tracked without having to create thousands of rows in the database that track them.

So!  That means that when building up a commit, we are actually building the commit manifest incrementally through staging, so that when it comes time to commit, delta just turns the stage into the next commit with a (ideally almost instant) modification to make the stage the new HEAD commit.

That's the goal.  How do we do it?  Ideas:

- Add `tracked_rows_added` and `stage_rows` columns (type `jsonb`) on the repository table that will contain all staged rows.  It could default to the previous (HEAD) commit's manifest and then just be incrementally modified, or alternately it could be just the rows that have been staged, so that the next commit is the staged rows PLUS the previous commit's manifest.  On commit, empty the stage_rows object and create a new row in the `commit` table.
- Create a new row in the `commit` table the first time a row is staged, then have it be flagged as a candidate commit with a `candidate` boolean.  When there's a commit, just set the flag to false and set parent_id, and it's instantly a new commit.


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

The `delta.repository` table contains all repositories.  Each repository has columns:

- name
- head_commit_id
- checkout_commit_id
- tracked_rows (jsonb) - contains any rows that have recently been added to the repository, before they are staged  
- stage (jsonb) - contains the set of changes to be applied to the HEAD commit (referenced by `head_commit_id`) on the next commit.

### `repository.tracked_rows`

An array of `row_id`s, cast to json via `row_id::jsonb`:

```jsonb
[
    {
        "schema_name": "widget",
        "relation_name": "widget",
        "pk_column_names": ["id"],
        "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"]
    },
    {
        "schema_name": "widget",
        "relation_name": "widget",
        "pk_column_names": ["id"],
        "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"]
    }
]
```

### `repository.stage`

Changes to the current HEAD commit, with three sections:

- rows_added - `(meta.row_id::jsonb)[]`
- rows_deleted - `(meta.row_id::jsonb)[]`
- fields_changed - `(meta.field_id::jsonb)[]`

Example:

```json
{
    "rows_added": [
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
        },
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
        }
    ],

    "rows_deleted": [
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
        },
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
        }
    ],

    "rows_deleted": [
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
        },
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
        }
    ],

    "fields_changed": [
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
            "column_name": "post_js"
            "value_hash": "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",
        },
        {
            "schema_name": "widget",
            "relation_name": "widget",
            "pk_column_names": ["id"],
            "pk_values": ["018cfab5-70ad-7dd6-8f71-55e5a9ae8e8c"],
            "column_name": "css"
            "value_hash": "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50",
        }
    ]
}
```

