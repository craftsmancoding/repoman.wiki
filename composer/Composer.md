[Composer](https://getcomposer.org/) is a PHP package manager that finally brings something sensible to world of PHP development.  If you find a package on the [Packagist](http://packagist.org/) website, Composer makes it easier to use those libraries in your project.  Composer represents the future of PHP development, and Repoman attempts to make MODx package development compatible with it.

Before you you breathe a sigh of relief, we have to break it to you: Composer has sparse documentation, so for some of us, learning it can be a long and uncomfortable journey.  Keep your chin up: you will get it working sooner or later, and you do have the sympathy of many developers who have gone before you.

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
            "classmap":["src"]
        }
    }

The area to watch there is the "autoload" key: we only need to mess with this if we want to have our model classes loaded when we need them.  The default behavior would be to handle loading of classes manually and let composer handle the loading of the classes in the third-party vendor/ directory.

## Tutorial: Autoloading and Composer

Because the existing Composer tutorials leave something to be desired, let's strip this down to the bare bones and walk through a use-case.

1. Create a dedicated folder for your sample project.

2. Inside that folder, create a composer.json file and paste in the example from above.

3. Create the sub-directories where your PHP classes will live.  In the above example, we're using a directory named "src/".

4. Run `composer install` from within that directory.  This is a terminal command, so you first need to navigate to the correct directory using `cd`.  If you have had trouble downloading and installing composer, the simplest alternative is to download the composer.phar file to your local directory. (See [Installing Composer](https://getcomposer.org/doc/00-intro.md)).  When running the command from the phar file, modify it to this: `php composer.phar update`

After composer has run, it should create a "vendor" directory.  You should never need to edit the contents of this directory: leave that to composer.

5. Inside your src/ directory, create a file named "MyModel.php":


    class MyModel {
        public function test() {
            return 'Hello?';
        }
    }

6. Inside your src/ directory, create a file named "index.php":

    <?php
    // Adjust the path to your vendor/autoload.php as needed
    require_once dirname(dirname(__FILE__)).'/vendor/autoload.php';
    $MyModel = new MyModel();
    print $MyModel->test();
    ?>

7. Execute your index.php file via the command line (e.g. `php src/index.php`) or hit in in a browser (presuming your package directory is inside a web root).  

The expected result here is that the MyModel.php class should be autoloaded automatically without you having to explicitly require it and the script should output "Hello?" without any special include or require statements.

This is a process you may need to repeat several times while working on your project.  After adding new directories to your autoload-classmap, you will need to refresh the autoload settings by running the following command:

`composer dump-autoload `

Or, if you are using the phar:

`php composer.phar dump-autoload`

## Autoloading and MODX

One trick here is that MODX's file naming convention is not consistent with Composer's: Composer's conventions are that there should be one class per file and the filename should match the classname _exactly_, case and all (the file will have the ".php" extension).  MODX by comparison names its files in all lowercase and with a ".class.php" extension.

However, Composer does support the MODX convention, so if you want to autoload your model classes, you do it by updating your "autoloading" section to match the directory structure your package is using.

The old-school traditional MODx directory structure would look like this:

    "autoload": {
        "classmap":["core/components/mypkg/model/mypkg/"]
    }

However, a simplified directory structure would put our core classes inside a "src/" directory.  To customize your package structure, you will want to set a couple Repoman-specific attributes (i.e. attributes that are not used by composer):

    {
        "autoload": {
            "classmap":["src/model/mypkg/"]
        },
        "src_dir": "src/",
        "assets_dir" : "assets/",
        "docs_dir" : "docs/"
    }

WARNING: Remember to run `composer dump-autoload` after editing your composer.json's autoload configuration.

See the dedicated page on [Autoloading].