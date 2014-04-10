Repoman can be run from the command line by calling the `repoman` file with various arguments.

## Usage:

    php repoman <function> [options]

### Available Functions:

* build        - Build a MODX transport package
* export       - Export elements and objects from MODX into your repository filesystem
* graph        - View an object's data structure
* help         - Get help on any command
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

## Export

Export MODX elements and objects from MODX into your repository.  This functionality 
exists so you can grab existing MODX data and make it a part of your package.  For Elements
(Snippets, Chunks, Templates, Plugins, and TVs), this will create a static version of the
Element with the source content in your local repository.  For other objects (e.g. System
Settings), this will save a copy of the object as an array in your local repository. 


Usage:

    php repoman export <pkg_root_dir> --classname=<classname> --where=<json_criteria>
    

Options:

    --classname (string) 
        Required: you must specify which type of object you are exporting.

    --where (json)
        This parameter allows you to specify the search criteria for your export. If omitted, getCollection
        is run without any filter parameters.

    --move (boolean, default false)
        Affects only elements: if set, the original element will be updated to be a static element
        with its source in the new location.  If not set, a "snapshot" copy of the element is created
        and the original is left untouched.
        
    --target (string, required)
        Specify which seed directory where your exported files will be written, relative to your seeds_dir.
        
    --package (string)
        Syntax is a colon-sparated string:
            <model>:model/:<tableprefix>
        It's recommended that you instead set the "packages" array in your config.php. See example below.
        If you have customized the "orm_path" setting, make sure the paths here reflect that!

    --limit (integer)
        Because recordsets may be large, seed files are limited to a given number of records.  If you find
        that too many seed files are being created, then increase this number.  If your records are so large
        that PHP is having a hard time writing or slurping the files, decrease this number.
        Default: 50
        
    --debug (boolean, default false)
        If set, no action is taken, but the raw SQL query will be returned including a list
        of results found.


Because its laborious to pass the package parameter via the command-line, it's recommended that you set the 
"packages" array in your composer.json, e.g. 

    "packages":[
        {
            "pkg":"moxycart",
            "path":"model/",
            "table_prefix": "moxy_"
        }
    ]


Examples:

Exporting a template:
        
    php repoman export /path/to/my/repo --classname=modTemplate '--where={"templatename":"Home Page"}' --target=dev

Exporting Multiple Templates by name:

    php repoman export /path/to/my/repo --classname=modTemplate '--where={"templatename:IN":["Home Page","Contact"]}' --target=dev

Exporting a Plugin with its events:

    php repoman export /path/to/my/repo --classname=modPlugin '--graph={"Events":{}}' '--where={"name":"Bloodline"}' --target=prod


See Also: http://rtfm.modx.com/xpdo/2.x/class-reference/xpdoquery/xpdoquery.where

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

