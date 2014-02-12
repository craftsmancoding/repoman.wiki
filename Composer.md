[Composer](https://getcomposer.org/) is a PHP package manager that finally brings something sensible to world of PHP development.  If you find a package on the [Packagist](http://packagist.org/) website, Composer makes it easier to use those libraries in your project.  Composer represents the future of PHP development, and Repoman attempts to make MODx package development compatible with it.

Before you you breathe a sigh of relief, we have to break it to you: Composer has sparse documentation, so for some of us, learning it can be a long and uncomfortable journey indeed.

## composer.json

Repoman reads your composer.json file.  You can read up about the supported [composer.json schema](https://getcomposer.org/doc/04-schema.md), or take a look at the sample **composer.json** below:


    {
        "name": "vendorname/packagename",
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
                "src/","src/model/mypkg/"]
        }
    }

## Problems with Composer Autoloading and MODX

The biggest problem with using composer to do your autoloading is that MODx's file naming convention is not compatible with what composer expects.  Composer expects your classname (plus a ".php" suffix) to match your filename exactly, and this is case-sensitive.  So "MyClass.php" should house a class named "MyClass".  

Unfortunately, the easiest "solution" here is to handle your own loading and leave the autoloading to the third-party vendor directory.