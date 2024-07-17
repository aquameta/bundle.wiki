Why JSONB?
==========

The initial approach with pg_delta was to model the entire repository, track, stage and commit pipeline as relational data.  This approach works functionally, but has a drawback:  Performance.  Each commit contains rows, which contains fields, which reference blob literal values.  If the repository data structure is modeled relationally, a row has to be inserted into the database every time you track, stage and commit -- not just a row for every row in the commit, but a row for every field of every row in the commit.  A table that has 10 columns and 100 rows would need to insert 100 rows for every row, plus 100 x 10 = 1000 rows for every field.  Inserting this many rows is a hard bottleneck on performance and pg_delta will never be fast unless we change approaches.

So, I'm starting a new branch that handles things totally differently -- it stores commit contents in a jsonb column called *manifest*, so that creating a commit needs to only insert one row, with a complex jsonb data structure describing its contents.


Data Structures
===============

## Repository

The `delta.repository` table contains all repositories.  Each repository has columns:

- name
- head_commit_id
- checkout_commit_id
- tracked_rows (jsonb) - contains any rows that have recently been added to the repository, before they are staged  
- stage (jsonb) - contains the set of changes to be applied to the HEAD commit (referenced by `head_commit_id`) on the next commit.

### `repository.tracked_rows` column

An array of `row_id`s, cast to json via `row_id::jsonb`:

```json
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

### `repository.stage` column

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


## Commit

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
