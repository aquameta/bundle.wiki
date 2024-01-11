This page discusses design decisions around a repository's data structures.

## 1. Literal Value Storage

Field values are hashed and stored in the blob table.  This saves space because the same literal value never needs to be stored twice.

This could be optimized further, however.  For large values that contain many small changes, it could be useful to employ a chunking strategy.  TBD.

## 2. Full-Snapshot vs Delta-based Commits

When a new commit is created, what is stored in the database?  The two main options are a) store a full snapshot of the commit's rows and fields, or b) store only a delta, what changed since the previous commit.  Here is a description of each approach and their advantages and disadvantages.

### a) Full-Snapshot

A commit is a *full snapshot* of every tracked row in the repository at commit-time.

This approach is architecturally simple and fast to checkout, because there isn't much logic, simply recreate all the rows as they were committed.  However, it can be potentially extremely inefficient, depending on the frequency of commits and the number of changes each commit contains.  If, for example, a repository contains thousands of rows, but just a few of those rows are being changed per-commit, making a copy of thousands of rows upon each commit contains a lot of duplication, and requires a lot of disk IO, and most of this information is already in the repository.

### b) Additive/Delta-based

Each commit records the *difference* between it and its parent.

With this approach, commit size varies based on the size of the *change* rather than the size of the commit as a whole.  Commits are faster to create, because they're only capturing change rather than full-state, which means they also take up less disk space.  However this architecture is significantly more complex than simply taking a full snapshot.  It also is potentially slower on checkout, because rather than having a full snapshot of the commit's rows, it must be constructed by aggregating the changes in its ancestry, basically replaying every change since the beginning of time.

Commits also need to record the *sequence* in which rows should be checked out, to honor dependencies.  However, since additive commits only record what changed, not the entire commit, there needs to be something fancy here.  TBD.

The commit's contents are reconstructured for checkout as follows:

1. Builds a commit ancestry chain beginning with the commit to be checked out, and traversing each commit's parent_id until it reaches the trunk commit or a "full snapshot" commit.
2. Aggregate all rows created at every level of the ancestry chain, except rows that were deleted by a more recent commit.  These are the rows that are in the commit.
3. Reconstruct the fields on these rows by taking the most recent commit_field_change.  Some figuring still to do here.

So now we have the *contents* of the commit, but still need to compute it's order.   How?

1. The first commit only contains new added rows, so its dep_sequence as compute is correct and complete.
2. Subsequent commits will need to interject their changes into the previous commit's dep_sequence:
  -  new rows are inserted with a dep_sequence that fits with previous rows
  - field changes can affect dep_sequence, if they change any foreign-keys or are in a cyclical meta row
  - rows deleted don't affect dep_sequence (unless we use a linked list!), they just disappear

So, dep_sequence needs to be some kind of sequence that can be added to indefinitely without having to re-number previous elements.  An integer sequence wouldn't work, maybe gank some ideas from geohashing, or use a linked list.

This is getting fairly complex.  Alternate ideas:
- Just bail on the whole thing and use full-snapshot commits, that contain the entire dep_sequence
- Compute dep_sequnce at checkout-time instead of at commit-time, so that once we have all the rows in the commit (which is plenty complex just on it's own), we recompute dep_sequence.  This doesn't work for meta rows because they aren't yet in pg_depend.  For table data, dep_sequence could be computed by inspecting the rows, but it would be crazy complex.
- Middle-ground:  Rows are full snapshot, but field changes are additive!  This actually might be kinda elegant and nice.

### c) Hybrid/User-Controlled

Each commit can either be full-snapshot or additive.  Let the user decide, potentially?  Periodic full-snapshots are nice because every time one is created, it can essentially act as the root commit for checkout, it's a milestone and there's no need to look further back in history.