Why JSONB?
==========

The initial approach with pg_delta was to model the entire repository, track, stage and commit pipeline as relational data.  This approach works functionally, but has a drawback:  Performance.  Each commit contains rows, which contains fields, which reference blob literal values.  If the repository data structure is modeled relationally, a row has to be inserted into the database every time you track, stage and commit -- not just a row for every row in the commit, but a row for every field of every row in the commit.  A table that has 10 columns and 100 rows would need to insert 100 rows for every row, plus 100 x 10 = 1000 rows for every field.  Inserting this many rows is a hard bottleneck on performance and pg_delta will never be fast unless we change approaches.

So, I'm starting a new branch that handles things totally differently -- it stores commit contents in a jsonb column called *manifest*, so that creating a commit needs to only insert one row, with a complex jsonb data structure describing its contents.


Data Structures
===============

## `delta.repository` Table

The `delta.repository` table contains all repositories.

### Columns

#### `name text` Column

#### `head_commit_id uuid` Column
The id of the commit that is currently being developed against.  Next commit will use this commit as its parent, and all track, stage and diff functions compare the live db against the contents of this commit.

#### `checkout_commit_id uuid` Column

The commit that is currently checked out into the database, maintained by the `delta.checkout()` function.  Separate from `head_commit_id` because...

#### `tracked_rows_added jsonb` Column

JSONB Array of `row_id::text` values  - rows that have recently been added to the repository, before they are staged.

```json

```

#### `stage_rows_added jsonb` Column

JSONB Object with key `row_id::text` and value of jsonb object with key *column name* and value *field value hash* - rows that have been staged for inclusion in the next commit, along with their value hashes at stage time.

```json
{
    "(shakespeare,character,{id},{Aaron})": {
        "id": "Aaron",
        "name": "Aaron",
        "abbrev": "AARON",
        "description": "a Moor, beloved by Tamora",
        "speech_count": 57
    },
    "(shakespeare,character,{id},{Bagot})": {
        "id": "Bagot",
        "name": "Bagot",
        "abbrev": "BAGOT",
        "description": "servant to King Richard II",
        "speech_count": 6
    }
}
```

#### `stage_rows_deleted jsonb` Column

JSONB Array of `row_id::text` values - rows that have been staged for deletion from the previous commit, to be excluded in the next commit

#### `stage_fields_changed jsonb` Column

JSONB Object with key `field_id::text` and value of *field value hash* at stage time.




## `delta.commit` Table

### Columns
#### `commit_time text` Column
#### `message text` Column
#### `author_name text` Column
#### `author_email text` Column
#### `parent_id  uuid` Column

References the previous commit, or is null if the row is the first commit to the repository.

#### `merge_parent_id uuid` column (uuid)

If this commit is a merge, references the second commit that is being merged with the `parent_id` commit.

#### `manifest jsonb` Column

Describes the contents of the commit, and contains the following root-level keys:

- `contents[]` - array of objects with keys:
    - `schema_name`
    - `relation_name`
    - `pk_column_names[]`
    - `pk_values[]`
    - `columns{}` - object containing keys matching column names, value is a sha256 hash of the field's database value
        - *column_name*: *field_value_hash*
        - e.g.`"post_js": "\\xb82eef4c7445be869ea581a6bcf9da58524f2c17784c1f63f0577bc4331b5f50"`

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
