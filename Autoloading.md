Autoloading is an integral part of [Composer](https://github.com/craftsmancoding/repoman/wiki/Composer) and it can solve some of the problems that exist when trying to execute a package's code in both production and development environments when the directory names and structure may be different.   

For autoloading to work, you just need to include your project's `/vendor/autoload.php` file.  When developing in MODX (and using Repoman), the trick is juggling the fact that your paths will be different while developing than they will in any production environment where your MODx package might get deployed.  

## Repoman Conventions

The simplest way to locate your autoload file while developing a MODX package using Repoman is to use code like the following:

    $src_dir = $modx->getOption('myvendor/mypackage.src_dir','', MODX_CORE_PATH.'components/myvendor/mypackage/');
    require_once $src_dir.'vendor/autoload.php';

Once you've loaded the autoload.php, you can instantiate classes from your vendor directory without having to explicitly include or require them.

## Autoloading Your Model Classes

You can edit your [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json) file to map to your own model classes.  Here's the "old-school" directory structure familiar to devs who have examined installed MODx components:

    {
        "autoload": {
            "classmap":["core/components/mypkg/model/mypkg/"]
        },
    }

A more "modern" directory structure avoids the "Department of Redundancy Department" folder names and simply puts your component files into a named directory such as "src/", all you need to do is tell Repoman where this directory is located by setting the *src_dir* attribute:

    {
        "autoload": {
            "classmap":["src/model/mypkg/"]
        },
        "src_dir": "src/",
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
