Repoman can be run from the command line.

## Install

Install all elements and run all migrations in the package directory.

    php repoman.php install /path/to/package

This is equivalent to running the following commands:

* import
* migrate reset

## Import

Import the elements and objects in the package's directory.

    php repoman.php import /path/to/package

This does not run any database migrations.

## Migrate

Run the database migrations defined in the package directory.

    php repoman.php migrate /path/to/package

* reset
* up
* down

This does not 

## Seed

Populate the database with seed data.

    php repoman.php seed /path/to/package

## Build

Builds a MODX transport package from the files in the package directory.

    php repoman.php build /path/to/package