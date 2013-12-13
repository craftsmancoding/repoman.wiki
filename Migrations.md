Technically, MODX doesn't use [migrations](http://en.wikipedia.org/wiki/Schema_migration), but Repoman lets you manage your custom database tables via a file-naming convention that approximates migrations.

## Special Files

Your migrations should live inside core/components/$package/migrations/

* install.php : represents the baseline of your database.  This should include any "seed" data that is necessary for production usage. This file should not be changed after your AddOn has been publicly released: when installing via transport package, this file is only executed during the install.
* uninstall.php : clear out any custom database tables or modifications.
* seed.php : for development only!  Repoman will execute this file when it syncs a local development repository.  This file is not executed when building/installing a package, so it should not contain any data destined for production use.

Any other file in the migrations directory should be named using the package version number so that the files may be sorted and executed in a given order.  


## Usage

When using the Repoman custom manager page (CMP) or the *repoman.php* command-line utility, the following files are executed in order:

* uninstall.php (reset the database state: get a clean slate)
* install.php (install any modifications)
* --any version specific files executed here in order--
* seed.php  (populate the database with sample data)

## Version Numbers

When you name a migration file according to a version number, it is critical that you specify a *fully qualified version number*.  In MODX, this means your version numbers will have 3 numeric regions, e.g. *2.0.0.php* and not "2.php".  This is critical to ensure that the files sort in the correct order. Do not include the release string (e.g. "pl" or "beta") in your migration file names!

Migrations work something like a play list in iTunes: each file represents changes to the database, and it is critical that they be "played back" in order.  If you do not name your files correctly, the list will not sort correctly and your migrations will fail.

When upgrading a package, PHP's version_compare() function is used to compare the version of the previously installed files to the version of the incoming update.  Any migration files that have a version older than incoming version will be ignored.
