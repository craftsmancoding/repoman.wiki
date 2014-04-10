Repoman can be run from the command line by calling the `repoman` file with various arguments.

## Usage:

    php repoman <function> [options]

### Available Functions:

* build        - Build a MODX transport package
* export       - Export elements and objects from MODX into your repository filesystem
* graph        - View an object's data structure
* import       - Import elements and objects from the filesystem into MODX 
* install      - Installs a dev version of your AddOn from its files in the filesystem
* migrate      - Manipulate database structure
* schema:write - Write an XML schema based on existing database tables
* schema:parse - Create PHP classes for the ORM layer from an XML schema file
* seed         - Install seed data into your database
* uninstall    - Remove all installed elements and migrations
* update       - Run any outstanding migrations, load new seed data, update permitted seed data.

------------------

## Build

Build a MODX transport package from the files in the specified repository directory.  You can then
submit this transport package to the official directory of MODX Extras ([http://modx.com/extras/](http://modx.com/extras/))
or you can copy the package to other MODX sites and install it there.

Usage:

    php repoman build <pkg_root_dir>

Make sure you have updated your package's config.php with the latest information.  The following
configuration details are required for a successful build:

* package_name
* namespace
* version
* release

These attributes should be set in your project's config.php file, however if you are feeling lazy
you can set the options at run-time using command-line options:

    php repoman build <pkg_root_dir> --version=1.0.0 --log_level=4
    
If you need to quote values, you should quote the key and the value, e.g.

    php repoman build <pkg_root_dir> '--package_name=My Package'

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