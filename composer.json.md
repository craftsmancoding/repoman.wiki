Rather than relying on its own config file, Repoman uses composer's config file: there is a lot of overlap, and composer doesn't care if Repoman looks for data in a few custom spots.

## Basic composer.json File

    {
        "name": "vendorname/packagename",
        "description": "My Description",
        "type": "library",
        "keywords": ["modx","extra","debug"],
        "homepage": "github.com/vendorname/packagename",
        "license": "GPL2",
        "authors": [
            {
                "name": "Some Body",
                "email": "somebody@doe.org",
                "homepage": "http://somebody.com"
            }
        ],
        "support": {
            "email": "support@example.org",
            "issues": "github.com/vendorname/packagename/issues",
            "forum": "forums.modx.com/",
            "wiki": "github.com/vendorname/packagename/wiki",
            "source": "github.com/vendorname/packagename"
        },    
    }



## Thorough composer.json File

    {
        "name": "vendorname/packagename",
        "package_name": "My Package",
        "description": "My Description",
        "type": "library",
        "keywords": ["one","two"],
        "homepage": "github.com/vendorname/packagename",
        "license": "GPL2",
        "authors": [
            {
                "name": "Some Body",
                "email": "somebody@doe.org",
                "homepage": "http://somebody.com"
            }
        ],
        "support": {
            "email": "support@example.org",
            "issues": "github.com/vendorname/packagename/issues",
            "forum": "forums.modx.com/",
            "wiki": "github.com/vendorname/packagename/wiki",
            "source": "github.com/vendorname/packagename"
        },    
        "require": {
            "php": ">=5.3"
        },
        "autoload": {
            "classmap":[
                "model/mypkg/",
                "model/othermodel/",
            ]
        },
    }

------------------------

## Attributes

Repoman relies on its own node within the composer.json array structure.  Here are the keys to success:

**name** : _(string)_ Human readable name of the package.

**namespace** : _(string)_ the MODx namespace for the package.  Traditional MODx code will use a single lowercase word without slashes for the [MODX Namespace](http://rtfm.modx.com/revolution/2.x/developing-in-modx/advanced-development/namespaces). If omitted, Repoman will take the package name from Composer's package name, e.g. Repoman would use `packagename` if your Composer package was defined as `vendorname/packagename`.

**version**: _(string)_ MODx packages require a version number to help identify when upgrades are required. Composer recommends that you do _not_ use a "version" attribute and instead use tags in your Git repo.  The MODx version should be 3 digits with a release suffix, e.g. "1.0.2-pl".  This is important so MODx when update scripts should be run.

**src_dir**: _(string)_ Normally your package's root directory is what get installed to "core/components/{namespace}/".  Think of this like you're putting the "core/components/{namespace}/" under  version control.  Set the **src_dir** only if you wish to install your components inside a sub-directory of "core/components/{namespace}/".  The recommended setting here is leave this blank.

**assets_dir**: _(string)_ This directory containing assets that will be installed to "assets/components/{namespace}/". Default: "assets/"

**docs_dir**: _(string)_ This directory contains your package documentation, e.g. your license.txt, changelog.txt, and readme.txt.  Default: "docs/"

**seed**: _(array)_ Any subdirectories 

**build_attributes**: _(hash)_ a data structure defining how the various custom objects are to be installed.