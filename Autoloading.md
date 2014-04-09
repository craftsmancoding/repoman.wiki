Autoloading is an integral part of [Composer](https://github.com/craftsmancoding/repoman/wiki/Composer) and the "new PHP".  It can solve some of the problems that exist when trying to execute a package's code in both production and development environments when the directory names and structure may be different.   

For autoloading to work, you need to do a few things: 

* Organize your project so your classnames and PHP namespaces correspond to your directory structure.
* Define a valid "autoload" scheme in your [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json) file.
* Run `composer install` or re-run `composer update` to ensure that the autoload files are regenerated.
* Include your project's `/vendor/autoload.php` file in any code where you want classes to be autoloaded.

Let's go through this to-do list, starting with the last item because it's the simplest.

## Repoman Conventions

Remember the trick to including any file when using Repoman is to leverage getOption so it returns your local directory when developing and the production directory when the code is installed via package.  Here you can see an example of including your `vendor/autoload.php` file:

    $core_path = $modx->getOption('myvendor/mypackage.core_path','', MODX_CORE_PATH.'components/mypkg/');
    require_once $core_path.'vendor/autoload.php';

In a perfect world, this is the only file you would need to include.

## Folder Structure vs. composer.json

Let's look at a couple common scenarios.

### Standard ###

The MODX standard is to put all of xPDO's ORM classes into your packages `model/` directory.  You can generate your xPDO class files in the standard locations and then use the autoload "classmap" attribute in your `composer.json`:

    "autoload": {
        "classmap":["model/mypkg/"]
    }

Once you re-run `composer update`, any classes you have inside your `model/mypkg/` directory can simply be instantiated with no need to include them first. 

For example, your file might be `model/mypkg/something.class.php`, and it contains `<?php class Something { ... } ?>`, inside your Plugins, Snippets or other code, you can use that class simply by referencing the class name:

    <?php
    // as long as you've included vendor/autoload.php somewhere, instantiation will automatically trigger
    // the file to be included:
    $Something = new Something();
    ?>

The bigger your project, the more classes you might have, and the greater need for autoloading.

## Autoloading Your Model Classes

You can edit your [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json) file to map to your own model classes.  Here's the "old-school" directory structure familiar to devs who have examined installed MODx components:


        "autoload": {
            "classmap":["model/mypkg/"]
        },


A more "modern" directory structure avoids the "Department of Redundancy Department" folder names and simply puts your component files into a named directory such as "src/", all you need to do is tell Repoman where this directory is located by setting the *src_dir* attribute:


        "autoload": {
            "classmap":["src/model/mypkg/"]
        }



WARNING: Remember to run `composer dump-autoload` after editing your [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json) autoload configuration.

## Gotchas with the "use" Keyword

You need to keep a couple caveats in mind regarding the "use" keyword and MODx, particularly when it comes to Plugins and Snippets.  The thing to remember is that _all of your Plugin and Snippet code is cached before it is executed, even if you are using a static element._  

That means that a Snippet that tries to use the "use" keyword:

    <?php
    /**
     * @name MySnippet
     */
    use \Michelf\Markdown; // <-- Illegal!
    return Markdown::defaultTransform($content);

Actually is run from a cached file like this from inside `core/cache/includes/elements/modsnippet`:

    <?php
    function elements_modsnippet_5($scriptProperties= array()) {
    global $modx;
    if (is_array($scriptProperties)) {
    extract($scriptProperties, EXTR_SKIP);
    }
    /**
     * @name MySnippet
     */
    use \Michelf\Markdown; // <-- Illegal!
    return Markdown::defaultTransform($content);

And that generates an error because:

> The use keyword must be declared in the outermost scope of a file (the global scope) or inside namespace declarations. 

(From the [PHP Manual](http://www.php.net/manual/en/language.namespaces.importing.php))

**You cannot use the "use" keyword directly inside your Plugins or Snippets.**  You must either include another file that makes use of this keyword, or you must provide the fully qualified classname.

So instead you can use the fully qualified classname, e.g.

    <?php
    /**
     * @name MySnippet
     */
    // Instead, use the fully qualified classname
    return \Michelf\Markdown::defaultTransform($content);

Or, you would need to include a separate file from your Snippet, e.g. 

    <?php
    /**
     * @name MySnippet
     */
    $src_dir = $modx->getOption('myvendor/mypackage.src_dir','', MODX_CORE_PATH.'components/myvendor/mypackage/');
    require_once $src_dir.'vendor/autoload.php';

    // loaded by the autoloader if you have specified the proper autoloader classmap in your composer.json
    $MyModel = new MyModel(); 
    return $MyModel->do_something(); 

Once you are calling a separate file, 


## Plugins

You can rely on autoloading of your own 
Autoloading in plugins 

    foreach ($modx->pluginCache as $pluginid => $def) {
        if ($def['name'] == 'MyPlugin') {
            require_once dirname(dirname(dirname(dirname(MODX_BASE_PATH.$def['static_file'])))).'/vendor/autoload.php';         
        }
    }

See [Issue 11129](https://github.com/modxcms/revolution/issues/11129)

## Snippets