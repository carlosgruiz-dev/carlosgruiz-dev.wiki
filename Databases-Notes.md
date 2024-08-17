## PostgreSQL

### Change PostgreSQL data directory on Windows

source: [how to change PostgreSQL data directory?](https://stackoverflow.com/a/22596594)

1. Stop Postgres (you can use the control panel to find the correct service name) `net stop <name_of_the_service>`
2. Make sure Postgres is not running (e.g. using ProcessMonitor)
3. Remove the Windows service using `pg_ctl unregister -N <name_of_the_service>`
4. Make sure Postgres is not running
5. Move the data directory to the new location (or maybe only copy it, so that you have a backup)
6. Re-create the service using (this assigns `postgres` as the service name) `pg_ctl register -N postgres -D c:\new\path\to\datadir`
7. Start the service `net start postgres`
8. run psql to verify that Postgres is up and running `psql -U postgres`
9. Verify the running server is using the new data directory `show data_directory;`

Details on how to use `pg_ctl` can be found in the manual [here](https://www.postgresql.org/docs/current/static/app-pg-ctl.html).

### Trigger for `updated_at` column

Function:

```sql
CREATE FUNCTION update_at_set_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ language 'plpgsql';
```

Create trigger:

```sql
CREATE TRIGGER my_table_updated_at BEFORE UPDATE
  ON my_table
  FOR EACH ROW
EXECUTE FUNCTION update_at_set_timestamp();
```

## H2

### Start server

- Download and install from [here](https://www.h2database.com/html/download.html)

```bash
$ java -cp h2*.jar org.h2.tools.Server
$ # for the list of options type:
$ # java -cp h2*.jar org.h2.tools.Server -?
```

Example:
```bash
$ java -cp ./h2-1.4.200.jar org.h2.tools.Server -tcp -tcpAllowOthers -tcpPort 5234 -baseDir ./ -ifNotExists
```

## MySQL

### Add a column to an existing table

```sql
ALTER TABLE table
ADD [COLUMN] column_name column_definition [FIRST|AFTER existing_column];
```
(using the keywords `FIRST` and `AFTER` we can place the new column in any position in the table)

[source](https://www.mysqltutorial.org/mysql-add-column/)

### Cloning a MySQL database on the same MySQL instance

```bash
mysqldump -u <user name> --password=<pwd> <original db> | mysql -u <user name> -p <new db>
```

[source](https://stackoverflow.com/a/675299)

### Create read-only user in MySQL

```sql
CREATE USER 'youruser'@'localhost' IDENTIFIED BY 'yourpassword';
```

You can change `'localhost'` whith the ip address of the connection source or `'%'` to open to all sources.

```sql
GRANT SELECT ON yourdatabase . * TO 'youruser'@'localhost';
```

Be sure you grant the `SELECT` privileges to all sources of connection you want.

Finally apply the new user and privileges.

```sql
FLUSH PRIVILEGES;
```

[source](https://www.systemmen.com/database/mariadb-mysql/how-to-create-read-only-user-in-mysql-264.html)

### Executing SQL Statements from a Text File

#### from the terminal

```bash
$ mysql -u username -p database_name < file.sql
```

#### from a MySQL session

```
mysql> source file_name
mysql> \. file_name
```

[source](https://dev.mysql.com/doc/refman/8.0/en/mysql-batch-commands.html)

### How to determine which database is selected

```sql
SELECT DATABASE();
```

[source](https://stackoverflow.com/a/8096574)

### Remove a Not Null Constraint in MySQL

if you have a table like this,

```sql
CREATE TABLE something (
  id int(11) AUTO_INCREMENT PRIMARY KEY,
  name varchar(100) NOT NULL
);
```

To remove the `NOT NULL` constraint to `name` you must write:

```sql
ALTER TABLE something MODIFY name VARCHAR(100);
```

[source](https://popsql.com/learn-sql/mysql/how-to-remove-a-not-null-constraint-in-mysql/)

### Rename table

```sql
RENAME TABLE tb1 TO tb2;
```

or multiple tables as:

```sql
RENAME TABLE tb1 TO tb2, tb3 TO tb4;
```

[source](https://blog.marceloaltmann.com/en-how-to-rename-table-in-mysql-pt-como-renomear-tabelas-no-mysql/)

### script to backup a mysql database

```bash
#!/usr/bin/env bash
now=$(date +"%Y%m%d-%H%M")
mysqldump -u [your-user] -d [your-database] --password=******** > "[your-path]/backup-$now.sql"
echo "filename: backup-$now.sql"
```
