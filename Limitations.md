## Limitations in v0.1

In the initial version `v0.1` we do not support backing up a specific partition in a table. In this version, if you specify a partition table for backup, it will backup all the partitions in such table. It is not posible to specify a single partition as part of `--table` option; the backup tool will not detect the table and backup will fail.

We can't backup resource queue information. The utility `pg_dump` fails when trying to backup RQs. User roles can be backed up.