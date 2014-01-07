Repoman can be run from the command line by calling the *repoman.php* file with various arguments.

Remember: MODX is considered the "center" of the operations here, e.g. "install" means that the installation happens inside MODX.

* <a href="#Install">install</a>
* <a href="#Uninstall">uninstall</a>
* <a href="#Import">import</a>
* <a href="#Migrate">migrate</a>
* <a href="#Build">look</a>

## Install

Install into MODX all the package elements and run all package migrations.

    php repoman.php install /path/to/package

This is equivalent to running the following commands:

* import
* migrate

## Import

Import into MODX all package elements and objects from the package's directory. This does not execute any database migrations.

    php repoman.php import /path/to/package


## Migrate

Run the database migrations defined in the package directory.  This does not import or update any of the elements.

    php repoman.php migrate /path/to/package $command


## Build

Builds a MODX transport package from the files in the package directory.

    php repoman.php build /path/to/package