# Upgrading

By default, the packages include (and use) a SQLite3 database, thus rendering them portable
and keeping them compartmentalized. This, however, means that there is no per-user or system-wide
place where a database and configuration can be found and thus result in easier migration
between versions.

In order to import your existing data and configuration to a new package, you will have to use
the `arachni_web_import` executable and provide it with the directory of the previous package.

_Please be careful and perform a database backup if you have opted to use an external database
(like PostgreSQL) prior to performing the import._
