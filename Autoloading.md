Autoloading is an integral part of [Composer](https://github.com/craftsmancoding/repoman/wiki/Composer) and it can solve some of the problems that exist when trying to execute a package's code in both production and development environments when the directory names and structure may be different.   

For autoloading to work, you normally just need to include your project's `/vendor/autoload.php` file.  The trick comes when you have to juggle paths specific to your dev environment and different paths for any production environment where your MODx package might get deployed.  

## Repoman Conventions

The simplest way to locate your autoload file is to use code like the following:

    $src_dir = $modx->getOption('myvendor/mypackage.src_dir','', MODX_CORE_PATH.'components/myvendor/mypackage/');
    require_once $src_dir.'vendor/autoload.php';

Once you've loaded the autoload.php, you can instantiate classes from your vendor directory without having to explicitly include or require them.

## Autoloading Your Model Classes

You can edit your composer.json file to map to your own model classes.  Here's the "old-school" directory structure familiar to devs who have examined installed MODx components:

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

WARNING: Remember to run `composer dump-autoload` after editing your composer.json's autoload configuration.

## Namespaces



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

