Repoman can be run from the command line by calling the *repoman.php* file with various arguments.

## Install

Install all elements and run all migrations in the package directory.

    php repoman.php install /path/to/package

This is equivalent to running the following commands:

* import
* migrate reset

## Import

Import the elements and objects in the package's directory, but this does not execute any database migrations.

    php repoman.php import /path/to/package


## Migrate

Run the database migrations defined in the package directory.  This does not import or update any of the elements.

    php repoman.php migrate /path/to/package $command

**command**

* reset - equivalent to running down, then up. 
* up
* down - removes custom tables.


## Seed

Populate the database with seed data.

    php repoman.php seed /path/to/package $datafile

**$datafile (optional)**

Optionally, you can specify a datafile.  The default behavior is to iterate over all datafiles.

## Build

Builds a MODX transport package from the files in the package directory.

    php repoman.php build /path/to/package