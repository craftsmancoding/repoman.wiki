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

**namespace** : _(string, required)_ the MODx namespace for the package.  Traditional MODx code will use a single lowercase word without slashes for the [MODX Namespace](http://rtfm.modx.com/revolution/2.x/developing-in-modx/advanced-development/namespaces). If omitted, Repoman will take the package name from Composer's package name, e.g. Repoman would use `packagename` if your Composer package was defined as `vendorname/packagename`.

**version**: _(string)_ MODx packages require a version number to help identify when upgrades are required. Composer recommends that you do _not_ use a "version" attribute and instead use tags in your Git repo.  The MODx version should be 3 digits, e.g. "1.0.2l".  This is important so MODx when update scripts should be run.

**release**: _(string)_ indicates the type of version, e.g. "pl", "rc", "dev", or "beta".

**core_path**: _(string)_ For oldschool MODx development paths use "core/components/{namespace}/" (the default).  For new development with simplified folder structure is to set this value to blank ("").  The contents of the dir are what get installed to "core/components/{namespace}/" when the package is installed.

**assets_path**: _(string)_ This directory containing assets that will be installed to "assets/components/{namespace}/". For oldschool MODx development paths use "core/components/{namespace}/" (the default). Recommended value for new 

**docs_path**: _(string)_ This directory contains your package documentation, e.g. your license.txt, changelog.txt, and readme.txt.  Default: "docs/"

**chunks_path**: _(string)_ directory relative to **core_path** containing Chunks.  Default "elements/chunks".

**plugins_path**: _(string)_ directory relative to **core_path** containing Plugins.  Default "elements/plugins".

**snippets_path**: _(string)_ directory relative to **core_path** containing Snippets.  Default "elements/snippets".

**templates_path**: _(string)_ directory relative to **core_path** containing Templates.  Default "elements/templates".

**tvs_path**: _(string)_ directory relative to **core_path** containing Template Variables (TVs).  Default "elements/tvs".

**require_docblocks**: _(boolean)_ if true, elements must define docblocks in order to be imported.

**seeds_path**: _(string)_ Directory relative to **core_path** containing. Default: "model/seeds"

**seed**: _(array)_ sub-dir(s) inside **seeds_path** to crawl during migrate|build ops. 

**target**: _(string)_ seed directory where export operations should save data.

**build_attributes**: _(hash)_ a data structure defining how the various custom objects are to be installed.

**abort_install_on_fail**: _(boolean)_ should package installation halt if vehicles fail? Default: true.