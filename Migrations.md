Technically, MODX doesn't use [migrations](http://en.wikipedia.org/wiki/Schema_migration), but Repoman lets you manage your custom database tables via a file-naming convention that approximates migrations.

## Special Files

Your migrations should live inside `core/components/<namespace>/migrations/`

* **install.php** : represents the baseline of your database for a fresh install.  This should include any "seed" data that is necessary for production usage. You should make a copy of this file when you release your AddOn.
* **uninstall.php** : clear out any custom database tables or modifications.

Any other file in the migrations directory should be named using the package version number so that the files may be sorted and executed in a given order, e.g.

* **1.0.0.php** : first public release!
* **1.0.1.php** : patch
* **1.1.0.php** : New feature added 
* ...etc...

### Version Numbers

When you name a migration file according to a version number, it is critical that you specify a *fully qualified version number* with 3 numeric regions, e.g. `2.0.0.php` and not `2.php`.  This is critical to ensure that the files sort in the correct order. Do not include the release string (e.g. "pl" or "beta") in your migration file names!

Migrations typically work something like a play list in iTunes: each file represents changes to the database, and it is critical that they be "played back" in order (which is why you need to name them carefully).  However, MODX doesn't really do migrations: it has an ORM, so when you download the PHP code for the latest version of your AddOn, it describes exactly how the database should look -- it has no "memory" of how the ORM PHP classes got to where they are. 

When upgrading a package, PHP's version_compare() function is used to compare the version of the previously installed files to the version of the incoming update.  Any migration files that have a version older than incoming version will be ignored.


## Development Usage

When using the Repoman custom manager page (CMP) or the `repoman.php` command-line utility to install or migrate your package, the following files are executed in order:

* **uninstall.php** (reset the database state: get a clean slate)
* **install.php** (install any modifications)

This ensures a fresh copy of the database in its most recent state.  If you need to populate the database using sample data, then specify one or more seeds in your [config.php](https://github.com/craftsmancoding/repoman/wiki/config.php) (or using the command-line `--seed` option).  The version-specific migrations are not evaluated during development install or migrate operations.

## Sample install.php

    <?php
    /*------------------------------------------------------------------------------
    This file is included during package building and during database migration
    operations.
    ------------------------------------------------------------------------------*/
    if (!defined('MODX_CORE_PATH')) {return;}
    
    // Follow repoman's conventions here: this code can run in dev mode or in prod mode!
    $core_path = $modx->getOption('db_bliss.core_path','',MODX_CORE_PATH);
    
    $manager = $modx->getManager();
    $modx->addPackage('bliss',$core_path.'components/db_bliss/model/','myprefix_');
    $manager->createObjectContainer('Bliss');
    
    /*EOF*/

## Sample uninstall.php

Your `uninstall.php` file is your chance to be polite: remove any custom database tables and clean up after yourself.

    <?php
    if (!defined('MODX_CORE_PATH')) {return;}
    
    // Follow repoman's conventions here: this code can run in dev mode or in prod mode!
    $core_path = $modx->getOption('db_bliss.core_path','',MODX_CORE_PATH);
    $modx->addPackage('bliss',$core_path.'components/db_bliss/model/','myprefix_');
    
    $manager = $modx->getManager();
    $manager->removeObjectContainer('Bliss');
    
    /*EOF*/

## Releasing New Versions

This can get a bit tricky when you start releasing updates to your AddOn and your database changes over time.

When you release your package publicly for the first time, you need to remember its version number because it will be important when you add more migrations later on.  It can also be useful to notate somewhere (e.g. in your migration's comments) what the state of the database is for that release.

A couple pointers here: your MODX model classes and your `install.php` will _always_ describe the most current state of the database.  When an installed package is updated, the PHP model classes get updated _before_ your migrations are run.  That means that for an instant during installation, the PHP model classes are "ahead" of the database, and it is the job of your migration scripts to update the database from its previous state to the state expected by the current PHP model classes.

The installer will execute any migration scripts that are named with a version _greater than_ the old version of the installed package, but _less then or equal to_ the version of the package being run.

See the [Tutorial on using Custom Database Tables](https://github.com/craftsmancoding/repoman/wiki/Tutorial:-Custom-Database-Tables)