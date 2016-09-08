## Welcome
Welcome to the design page for hdb-backup! Here we will gather all the decisions and aspects relevant to the design of this tool, limitations and conventions.

## Rules to keep things tidy
* Do **not** include third party tools in the base repo. Dependencies can be packed in a release bundle
* Avoid pushing directly to master. We prefer branch model with PR and code reviews
* Use meaningful commit messages. You can use "fix bug" commit message in your local, but make sure you squash that commit before sending a PR
* Use `git rebase` before sending a PR. If you are not sure how this works, go through [this guide](https://www.atlassian.com/git/tutorials/merging-vs-rebasing/workflow-walkthrough)

## Design decisions
We are achieving parallel backups using PXF and external tables. The main idea is to create one external table per internal table and dump all the data. The backup folder structure must follow this pattern: 

```
$BACKUP_BASE/<backup_id>/<database_name>/metadata/<metadata_ddl_files>
$BACKUP_BASE/<backup_id>/<database_name>/data/<schema_name>/<table_name>/<datafiles>
```

The first location will contain all the DDLs required to restore the database. The second location will contain the actual data dumped from internal tables. Using this structure is very easy to iteratively discover and correlate backup files to database objects.

It is not clear if we are going to include Resources Queues, Users, Roles and/or Grants.

***
Code structure in the repository is as follows:

```
hawq_backup/
  REAMDE.md
  setup.py
  hawqbackup/
    main.py
    backup.py
    restore.py
    hawqlogger.py
  tests/
```

All the code related to this feature should be located in `hawqbackup` module. The script `main.py` is the responsible for parsing command line arguments and executing backup or restore action; this module is the one that executes and does actual work.

The script `backup.py` should contain all the logic related to backup data and metadata. It is also responsible for assigning a backup ID if not provided, preparing the folders in HDFS and creating the external tables. This script may also cleanup all the database objects created during backup operations, in either successful or error scenarios.

The script `restore.py` should contain all the logic related to restore data and metadata. It is responsible for restoring the database objects into a target database and loading the data from external tables pointing to backup files.

The script `hawqlogger.py` is a common logger for other scripts. The aim is to use a common logging format among all the scripts.