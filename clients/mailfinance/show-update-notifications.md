# Show Update Notifications

On the Mail Finance site, it appears there is some configuration to disable notifications about Plugin updates in the admin panel.

This makes it very difficult to find out if there are any updates to existing plugins available. In order to display these you can edit this line:

```php
define( 'DISALLOW_FILE_MODS', false );
```

Within the following files:&#x20;

* `config/environments/production.php`&#x20;
* `config/environments/staging.php`

You should now see plugin update messages on the `/wp/wp-admin/plugins.php` page.
