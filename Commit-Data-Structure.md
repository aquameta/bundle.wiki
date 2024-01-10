# Commit Data Structure

How do we represent a commit in the database?  The three main categories are full-snapshot, additive and hybrid.

## 1. Full-Snapshot

A commit is a *full snapshot* of every tracked row in the repository at commit-time.

This approach is architecturally simple and fast to checkout, because there isn't much logic, simply recreate all the rows as they were committed.  However, it can be potentially extremely inefficient, depending on the frequency of commits and the number of changes each commit contains.  If, for example, a repository contains thousands of rows, but just a few of those rows are being changed per-commit, making a copy of thousands of rows upon each commit contains a lot of duplication, and requires a lot of disk IO, and most of this information is already in the repository.

## 2. Additive/Delta-based

Each commit contains the *difference* between it and its parent.

With this approach, commit size varies based on the size of the *change* rather than the size of the repository as a whole.  Commits are faster to create, because they're only capturing change rather than full-state, which means they also take up less disk space.  However this architecture is significantly more complex than simply taking a full snapshot.  It also is potentially slower on checkout, because rather than having a full snapshot of the commit's rows, it must be constructed by aggregating the changes in its ancestry, basically replaying every change since the beginning of time.

## 3. Hybrid/User-Controlled

Each commit can either be full-snapshot or additive.  Let the user decide, potentially?