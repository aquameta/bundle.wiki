References
==========
- [JSONB Cheatsheet](https://dev.to/ftisiot/postgresqlr-jsonb-cheatsheet-complete-fast-lookup-guide-2o2m) - ([pdf](https://cdn.sanity.io/files/sczeoy4w/production/065818a8cd88cd048137368e5710ec35c0361185.pdf))
- [jsonPath Online Evaluator](https://jsonpath.com/)


JSONB Performance
=================

- [Understanding JSONB Performance](https://postgresql.us/events/pgconfnyc2021/schedule/session/891-understanding-of-jsonb-performance/) - Talk @ PGConf NYC
- [Postgres performance cliffs with large JSONB values and TOAST](https://pganalyze.com/blog/5mins-postgres-jsonb-toast)


Database Object Dependencies and pg_depend
==========================================
- Some guy Joel Jacobson of Stockholm seems to be super into this stuff.  [This thread](https://www.postgresql.org/message-id/flat/AANLkTimFbgNB9wpbkULSxOdzPRAUgj8TjxYVfWmgfaaE%40mail.gmail.com#af887127a3c3b5a3e24758764484c050) lead to the [pov](https://github.com/gluefinance/pov) project which is very much related but also very old.  He works at a company called Trustly and gave [this talk](https://joelonsql.com/wp-content/uploads/2022/01/pgconf-2014-trustly.pdf).  Talk references [plpgsql_check](https://github.com/okbob/plpgsql_check) which could be useful.