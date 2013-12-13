Technically, MODX doesn't use [migrations](http://en.wikipedia.org/wiki/Schema_migration), but Repoman lets you manage your custom database tables via a file-naming convention that approximates migrations.

## Special Files

Your migrations should live inside core/components/$package/migrations/

* install.php : create the initial state of your database. This should include any "seed" data that is necessary for production usage.
* uninstall.php : clear out any custom database tables or modifications.
* seed.php : for development only!  Repoman will execute this file when it syncs a local development repository.  This file is not executed when building/installing a package, so it should not contain any data destined for production use.

Any other file in the migrations directory should be named using the package version number so that the files may be sorted and executed in a given order.  


## Development Usage

When using the *repoman.php* command-line utility, the following files are executed in order:

* uninstall.php (reset the database state: get a clean slate)
* install.php (install any modifications)
* --any version specific files executed here in order--
* seed.php  (populate the database with sample data)


