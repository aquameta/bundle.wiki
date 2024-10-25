Commits are now `jsonb` structures, so you don't have to insert a new row for each row+field on every commit.  Much improved.

However, literal values are still hashes/blobs, which means a new row insert into `delta.blob` for every field.  Very slow.

SO.  What do we do with blobs?  a) keep it.  b) something else.