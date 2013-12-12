### Namespace vs. Repository Name

Namespace is the lowercase version of the Repository name.  E.g. if you clone git@github.com:you/MyPkg.git, the namespace inside of MODX will be "mypkg", so your folders inside of core/components/ and assets/components/ must use the lowercase name.

### Package Info

info.php should contain all your package's info.  Sample coming... this is only required for building a package, not for dev work.

### core_path and assets_url

Throughout your code, you should never hard-code the MODX_CORE_PATH or the MODX_ASSETS_URL.  Give precedence instead to your package's settings with a prefix of "yourpkg.", then fallback to the MODX defaults. For example:

    $core_path = $modx->getOption('mypkg.core_path','',MODX_CORE_PATH);
    require_once($core_path.'components/mypkg/some/file.php');

Be especially vigilant about this if you are using a lot of HTML templates and chunks that reference asset URLs.

### Migrations

Technically, MODX doesn't use migrations, but Repoman lets you manage your custom database tables via a file-naming convention that approximates migrations.

#### migrations/ special files

* install.php
* uninstall.php
* seed.php

Any other file in the migrations directory should be named using the package version number so that the files may be sorted and executed in a given order.  