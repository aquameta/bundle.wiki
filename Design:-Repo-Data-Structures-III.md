Here is a general overview of the central decision point of pg_delta, its data structures.

## Data Structures

Delta needs to represent the following as data structures:

### Commit
- rows
  - ordered in checkout order (reverse delete order)
  - unique
- fields
  - column/value set for each row

### Repository
- `tracked_rows_added`
  - unique
- `stage_rows_to_add`
  - unique
  - order doesn't matter (computed at commit time)
- `stage_rows_to_remove`
  - same as to_add
- `stage_fields_to_change`


## Logical Operations

The following logical operations need to occur (quickly):

- `commit(repo,...)`
  - new `rows` = (`parent_commit.rows` + `stage_rows_to_add`) - `stage_rows_to_remove`
  - new `fields` = (`parent_commit.fields` + `stage_rows_to_add.fields`) - `stage_rows_to_remove.fields`
- `checkout(commit)`
  - upsert commit rows join commit fields into live db
- `track_untracked_rows(repo, relation_id)`
- `stage_tracked_rows(repo)`
- `stage_updated_fields(repo)`
- `stage_removed_rows(repo)`
- `stage_changed_fields(repo)`


## Approaches

- hyper-normalized - tables/rows for every row, field in both stage and commit (the old bundle way)
- hyper-jsonb - commit has only a jsonb manifest which contains everything in the commit.  repository has stage and track jsonb objects.
- array
- hstore
- others?