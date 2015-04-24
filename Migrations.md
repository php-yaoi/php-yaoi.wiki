# Migrations

When you need to perform some modification of your application data, you can use `Migration` for that.

`Migration` is as a structure that contains code for applying modification and optionally for rollback and getting current state of applicability. 

```php
        $migration = new Migration('MyMigrationId', function () use ($db) {
            // apply code
            $db->query("CREATE TABLE `test` (`id` INTEGER)");
        }, function () use ($db) {
            // rollback code
            $db->query("DROP TABLE `test`");
        }, function () use ($db) {
            // isApplied code (returns true or false)
            return $db->query("SHOW TABLES LIKE 'test'")->rowsAffected() !== 0;
        });
```

`Migration` constructor
```php
    public function __construct($id, Closure $apply, Closure $rollback = null, Closure $isApplied = null)
```
If `$isApplied` is `null`, migration status is tracked my `Migration_Manager` itself allowing only applying migration only once.

Each `Migration` is identified by unique developer-defined string. 

You can implement `Migration_Provider` to declare your class special data requirements.

You can stack migrations with `Migration_Manager` and `Migration_Dsn`. `Migration_Manager` behaves as basic `Client`.

`Migration_Manager` can apply and rollback migrations with saving status to a `Storage`.
`Migration_Manager` is defined by a `Migration_Dsn`.

```php
        Migration_Manager::$conf['default'] = function(){
            $dsn = new Migration_Dsn();
            $dsn->storage = 'serialized-file:///conf/migrations.lock';
            $dsn->run = function(Migration_Manager $m){
                // Add migration for TASK-1234
                $m->perform(new Migration('TASK-1234', function(){
                    Database::getInstance()->query("ALTER TABLE `table1` ADD COLUMN `field` CHAR(1) DEFAULT NULL");
                }));

                // Rollback migrations for TASK-1123
                $m->perform(new Migration('TASK-1123', function () {
                    Database::getInstance()->query("ALTER TABLE `table2` ADD COLUMN `field2` CHAR(1) DEFAULT NULL");
                }, function () {
                    Database::getInstance()->query("ALTER TABLE `table2` DROP COLUMN `field2`");
                }), Migration::ROLLBACK);

                $m->perform(User::migrationCreateTable());
            };


            return $dsn;
        };
```

```php
Migration_Manager::getInstance()->run();
```