As things are now, there is only one "stage" per repository per database.  It exists as columns on the `repository` table:

- `repository.stage_row_added`
- `repository.stage_field_changed`
- `repository.stage_row_deleted`

The three columns hold the three types of changes that can be staged and committed:

- add a row
- delete a row
- change a field

Since the stage is a singleton per-repository, this means that only one user can have a staging environment per repository per database, and essentially if two people want to do VCS on the same repo at the same time, they need two copies of the database.

Underneath this limitation is the hard limitations of the database architecture, aka the "single source of truth", compared to the file system.  In the file system you can have as many checkouts of a repo as you want, in different directories.  The database is essentially a single checkout.  This might be a hard limitation:  When a user makes changes, they have to change the actual database that they're working on.  But it bears considering whether it would be possible for multiple people to do VCS on the same repository in the same database, or if pg_delta is hard-limited to a single-user-mode per repository per database.

The architectural question essentially is: Do we make a stage table and some kind of "active" stage per session, or do we just keep it as fields on the repository table?  The dream of multiple concurrent branches within a database, and some kind of session-level branch selection, is, dreamy.  But at this time, it is probably out of reach.

Multiple users can use *different* repositories on the same database at the same time, or they can share the same stage.  But there's only one stage per repository, and commit can only commit what's on the stage.  The way to do multi-user VCS on the same repository is to have multiple copies of the database, one user per repository per database, and then push and pull commits just like git does.  A database is a repository.  There is a production database, and developers also have their own working copies.
