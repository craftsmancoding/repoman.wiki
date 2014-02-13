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
                "src/model/mypkg/",
                "src/model/othermodel/",
            ]
        },
        "src_dir": "src/",
        "assets_dir" : "assets/",
        "docs_dir" : "docs/",
        "seed": ["base"],
    }

## Attributes

**name** : the namespace for the package.  Traditional MODx code will use a single lowercase word for the [MODX Namespace](http://rtfm.modx.com/revolution/2.x/developing-in-modx/advanced-development/namespaces), but the Composer standard is the `vendorname/packagename` syntax.  This should be lowercase.

**package_name**:

**src_dir**:

**assets_dir**:

**docs_dir**:

**seed**: