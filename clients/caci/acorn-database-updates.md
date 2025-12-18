# Acorn - Database updates

SSH into ken-web-svr03 (46.149.111.122) (the CACI live server) as creode (see LastPass).

Log into the database server (the password is in):

`/var/www/html/acorn.caci.co.uk/application/configs/application.ini in the first ; Database section):`

```shell
mysql -h ken-web-db03 -u acorndorking -p 
```

### Unlimited Lookups

Update the database by performing the following update statement, substituting the email address as appropriate:

```sql
UPDATE users SET whitelisted = 1 WHERE email = 'email@example.com';
```

Confirm that the database has been updated with:

```sql
SELECT email, whitelisted FROM users WHERE email = 'email@example.com';
```

### Adding a new administrator user <a href="#header-5n47b-adding-a-new-administrator-user" id="header-5n47b-adding-a-new-administrator-user"></a>

```sql
INSERT INTO users (first_name, last_name, email, insert_date)
  VALUES ('Admin', 'Istrator', 'email@example.com', now());
```

The site's 'Forgotten Password' functionality can the be used to allow the new user access.<br>

### Changing a existing user to administrator <a href="#header-7ams4-changing-a-existing-user-to-administrator" id="header-7ams4-changing-a-existing-user-to-administrator"></a>

```sql
UPDATE users SET admin = 'Y' WHERE email = 'email@example.com';
```

### Deleting an existing user <a href="#header-75idj-deleting-an-existing-user" id="header-75idj-deleting-an-existing-user"></a>

Find out if that user exists:

```sql
SELECT user_id, email from users WHERE email = 'email@example.com';
```

Delete user by their id:

```sql
DELETE FROM users WHERE user_id = <id>;
```

For more details use the following document: [https://docs.google.com/spreadsheets/d/1tGWqLyIit0OBQagg07OLjMQFCoulZM63HbdWLjZaDq0/](https://docs.google.com/spreadsheets/d/1tGWqLyIit0OBQagg07OLjMQFCoulZM63HbdWLjZaDq0/edit#gid=0)
