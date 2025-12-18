# Acorn - Postcode Updates

## Generate the file

CACI will send a CSV with the updated date in. This first needs to be run through the preprocessor.

```
php ./import_preprocessor.php filename.csv
```

This will create a import.sql file.

## Upload the file

Next upload the SQL file to the server. The current date should be included in the filename for clarity.

```
scp import.sql creode@195.173.82.183:/var/www/html/acorn.caci.co.uk/db_backups/postcode_directory_update/import_directory_{date}.sql
```

The next step happen on the server, so log in through ssh.

## Make a backup

For safety, make a backup of the database. Again, the date is used in the backup's filename.

```
cd acorn.caci.co.uk/db_backups
mysqldump -u acorndorking -p -h ken-web-db03 acorndorking | gzip > acorn-{date}.sql.gz
```

## Import the data

Now run the import script against on the database.

```
cd postcode_directory_update
mysql -u acorndorking -p -h ken-web-db03 acorndorking < import_directory_{date}.sql
```
