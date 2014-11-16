Repoman's configuration options extends the [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json) array structure via its "extra" node -- that's the spot that composer has reserved for third-party applications such as Repoman (lucky us!).  For example:

    {
        "extra": {
            "package_name":"MyPackage",
            "namespace":"mynamespace"
        }
    }

See [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json) for examples of valid files.

------------

## Definitions

The following configuration options are supported in the "extra" attribute for use in Repoman:

**package_name** : _(string)_ Human readable name of the package.

**namespace** : _(string, required)_ the MODx namespace for the package.  Traditional MODx code will use a single lowercase word without slashes for the [MODX Namespace](http://rtfm.modx.com/revolution/2.x/developing-in-modx/advanced-development/namespaces). If omitted, Repoman will take the package name from Composer's package name, e.g. Repoman would use `packagename` if your Composer package was defined as `vendorname/packagename`.

**version**: _(string)_ MODx packages require a version number to help identify when upgrades are required. The MODx version should be 3 digits, e.g. "1.0.2l".  This is important so MODx when update scripts should be run. This is _not_ the same as the version attribute in the main JSON block, and it is _not_ required to be pegged to a Git tag.

**release**: _(string)_ indicates the type of version, e.g. "pl", "rc", "dev", or "beta".

**core_path**: _(string)_ For oldschool MODx development paths use "core/components/{namespace}/", but that creates a "department of redundancy department" headache.  For development with a simplified folder structure the default value is blank ("") so that the folder containing your composer.json is considered your package root: the contents of this directory are what get installed to "core/components/{namespace}/" when the package is installed via a MODX transport package.  See the "omit" attribute for directories and files that are omitted from the final transport package.

**assets_path**: _(string)_ This directory containing assets that will be installed to "assets/components/{namespace}/". For oldschool MODx development paths used "core/components/{namespace}/", but to avoid the "department of redundancy" complexity, Repoman defaults to simply "assets/" and the folder will be moved into the correct location when a transport package is built.

**docs_path**: _(string)_ This directory contains your package documentation, e.g. your license.txt, changelog.txt, and readme.txt.  Default: "docs/"

**chunks_path**: _(string)_ directory relative to **core_path** containing Chunks.  Default "elements/chunks/".

**plugins_path**: _(string)_ directory relative to **core_path** containing Plugins.  Default "elements/plugins/".

**snippets_path**: _(string)_ directory relative to **core_path** containing Snippets.  Default "elements/snippets/".

**templates_path**: _(string)_ directory relative to **core_path** containing Templates.  Default "elements/templates/".

**tvs_path**: _(string)_ directory relative to **core_path** containing Template Variables (TVs).  Default "elements/tvs/".

**orm_path**: _(string)_  directory base for where xPDO stores its ORM classes, relevant for use with the addPackage() and addExtensionPackage() methods.  Default "model/".

**omit**: _(array)_ list files or directories relative to package root that should be ignored/omitted from packaging into `core/components/{$packagename}`, e.g. `["builds/"]`.  This is how you can ignore paths and prevent them from cluttering your transport package, e.g. to avoid distributing seed data or screenshots with your package.  Default: `["assets/","screenshots/","tests/","composer.json","composer.lock"]`.  If a value is specified, it will override and replace the default, so if you want to _add_ a file or directory to the default values, you must manually state the default values before appending a value to it.

**require_docblocks**: _(boolean)_ if true, elements must define docblocks in order to be imported.

**seeds_path**: _(array)_ sub-dir(s) relative to **core_path** containing seed data to be imported during build or install operations.  Default: `["model/seeds/"]`

**target**: _(string)_ specific path directory where export operations should save data. This attribute is most often passed as a command-line argument.  Default "model/seeds/" 

**build_attributes**: _(hash)_ a data structure defining how the various custom objects are to be installed.

    {
        "repoman": {
            "build_attributes":{
                "Currency": {
                    "preserve_keys":true,
                    "update_object":true,
                    "unique_key":true
                }
        }
    }

Each node inside of "build_attributes" defines a key for the classname and a value which is a hash with the following values:

* preserve_keys : boolean
* update_object : boolean
* unique_key : mixed - string for single column, array for compound keys
* related_object : boolean
* related_object_attributes : array

**abort_install_on_fail**: _(boolean)_ should package installation halt if vehicles fail? Default: true.