Rather than relying on its own config file, Repoman ties into composer's config file (`composer.json`).  Repoman relies on attributes added to the "extra" node.

## Basic composer.json File

As a reference, here is a standard `composer.json` file, one that has nothing to do with Repoman whatsoever:

    {
        "name": "vendorname/packagename",
        "description": "My Description",
        "type": "library",
        "keywords": ["modx","extra","debug"],
        "homepage": "github.com/vendorname/packagename",
        "license": "GPL-2.0+",
        "authors": [
            {
                "name": "Some Body",
                "email": "somebody@doe.org",
                "homepage": "http://somebody.com"
            }
        ],
        "support": {
            "email": "support@example.org",
            "issues": "http://github.com/vendorname/packagename/issues",
            "forum": "http://forums.modx.com/",
            "wiki": "http://github.com/vendorname/packagename/wiki",
            "source": "https://github.com/vendorname/packagename"
        },    
    }

-----------

## Repoman composer.json File

Here is an example of a more thorough `composer.json` file, including some Repoman-specific attributes in the "extra" node:

    {
        "name": "craftsmancoding/bloodline",
        "description": "Bloodline is a debugging tool for MODX Revolution that lets you track a rendered page back to its component parts, trace-out any tag, and view information and errors on any page.",
        "type": "library",
        "keywords": ["modx","composer","repository","manager","autoload","git"],
        "homepage": "https://github.com/craftsmancoding/bloodline",
        "license": "GPL2",
        "authors": [
            {
                "name": "Everett Griffiths",
                "email": "everett@craftsmancoding.com",
                "homepage" : "https://github.com/craftsmancoding/bloodline"
            }        
        ],
        "support": {
            "email": "donotreply@craftsmancoding.org",
            "issues": "https://github.com/craftsmancoding/bloodline/issues",
            "forum": "http://forums.modx.com/",
            "wiki": "https://github.com/craftsmancoding/bloodline/wiki",
            "source": "https://github.com/craftsmancoding/bloodline"
        },    
        "require": {
            "php": ">=5.3",
            "michelf/php-markdown": "1.4.0"
        },
        "autoload": {
            "classmap":["model/bloodline/"]
        },
        "extra": {
            "package_name": "Bloodline",
            "namespace": "bloodline",
            "version": "1.0.2",
            "release": "pl",
            "category":"Bloodline",
            "core_path": "",
            "assets_path" : "assets/",
            "docs_path" : "docs/"
        }
    }

------------------------

## Massive composer.json Example

Here is an example of a `composer.json` from [Moxycart](https://github.com/craftsmancoding/moxycart).  It features a long list of build-attributes for describing how seed-data for its custom tables should be packaged.

    {
        "name": "craftsmancoding/moxycart",
        "description": "A turnkey FoxyCart eCommerce solution for MODX Revolution.",
        "type": "library",
        "keywords": ["modx", "foxycart", "ecommerce"],
        "homepage": "github.com/craftsmancoding/moxycart",
        "license": "GPL-2.0",
        "authors": [
            {
                "name": "Everett Griffiths",
                "email": "everett@craftsmancoding.com",
                "homepage": "http://craftsmancoding.com"
            },
            {
                "name": "Nick Hoag",
                "email": "nick@craftsmancoding.com",
                "homepage": "http://craftsmancoding.com"
            },
            {
                "name": "Daniel Edano",
                "email": "daniel@craftsmancoding.com",
                "homepage": "http://craftsmancoding.com"
            }        
        ],
        "support": {
            "email": "donotreply@craftsmancoding.org",
            "issues": "http://github.com/craftsmancoding/moxycart/issues",
            "forum": "http://forums.modx.com/",
            "wiki": "http://github.com/craftsmancoding/moxycart/wiki",
            "source": "https://github.com/craftsmancoding/moxycart"
        },    
        "require": {
            "php": ">=5.3",
            "ezyang/htmlpurifier": "dev-master"
        },
        "autoload": {
            "classmap":["model/moxycart/"]
        },
        "extra": {
            "package_name": "Moxycart",
            "namespace": "moxycart",
            "version": "0.8.1",
            "release": "dev",
            "category":"Moxycart",
            "core_path": "",
            "assets_path" : "assets/",
            "seeds_path": ["model/seeds/base"],
            "packages":[
                {
                    "pkg":"moxycart",
                    "path":"model/",
                    "table_prefix": "moxy_"
                },
                {
                    "pkg":"foxycart",
                    "path":"model/",
                    "table_prefix": "foxy_"
                }
            ],
            "build_attributes":{
                "Currency": {
                    "preserve_keys":true,
                    "update_object":true,
                    "unique_key":true
                },
                "Product": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": "sku"
                },
                "Image": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": "url"
                },
                "Spec": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": "identifier"
                },
                "ProductSpec": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": ["product_id","spec_id"]
                },
                "VariationTerm" : {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": ["vtype_id","name"]
                },
                "VariationType" : {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": ["name"]
                },    
                "Store": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": ["uri"],
                    "related_objects": true,
                    "related_object_attributes": {  
                        "Products": {
                            "preserve_keys": true,
                            "update_object": true, 
                            "unique_key": ["sku"],
                            "related_objects": true,
                            "related_object_attributes": {
                                "Specs": {
                                    "preserve_keys": true,
                                    "update_object": true, 
                                    "unique_key": ["product_id","store_id"],
                                    "related_objects": true,
                                    "related_object_attributes": {            
                                        "Spec" : {
                                            "preserve_keys": false,
                                            "update_object": true, 
                                            "unique_key": ["identifier"]
                                        }    
                                    }                
                                },           
                                "Template": {
                                    "preserve_keys": false,
                                    "update_object": true,
                                    "unique_key": "templatename"
                                }
                            }
                        }
                    }         
                },
                "Review": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key" : ["email"]
                },        
                "Transaction": {
                    "preserve_keys": true,
                    "update_object": true, 
                    "unique_key": ["transaction_id"]
                }
            }
        }
    }

------------------------

## Attributes

Repoman relies on its own node within the `composer.json` array structure.  All of the keys below can be added within a node named "extra", which composer reserves for extending its normal functionality:

    {
        "extra": {
            "package_name":"MyPackage",
            "namespace":"mynamespace"
        }
    }

Here are the keys to success:

**package_name** : _(string)_ Human readable name of the package.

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

**seeds_path**: _(array)_ sub-dir(s) relative to **core_path** containing seed data to be imported during build or install operations.  Default: "model/seeds/"

**target**: _(string)_ specific path directory where export operations should save data. Default "model/seeds/"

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