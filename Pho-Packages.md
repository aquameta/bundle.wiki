A Pho Package is a commit tree, sub-selected from a Delta repository by a pho filter.

## Pho Packages

Pho Packages are distributions of software built in PostgreSQL and PostgreSQL data.  They can be exported to file for download, or pushed and pulled from one computer to another.

A Pho Package contains one or more "Releases", snapshots of a project at a particular points in time and state.  They're filtered from a delta repository by a Pho Filter, that selects a subset of commits from the repository and organizes them in a new tree, containing only commits suitable for release.  They're often filtered by, say, major version numbers, but can also be filtered based on time or other criteria.  For example, a package can contain just one release, say version 0.3, or it can contain an release history from 0.1 to 3.5, or it can contain a snapshot every 12 hours since January, etc.


## .pho files

Under the hood, each release in contains:

- tree of commits, each with a parent except the first commit
- the row data for each commit, along with each field's value hash
- a blob hash table containing all field values in the commit

It's represented as a JSON object, and saved to files with the .pho extension.

## pho CLI

The `pho` command-line interface creates and distributes packages.

