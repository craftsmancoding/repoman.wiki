Repoman is able to make MODX Revo development easier when certain conventions are followed.  Some conventions may be new to you, but many of them were inspired by development practices already in common use by the MODX community.  Some of the "conventions" are actually configurable, so check out the configuration options available in the [config.php] file.

### Constants: core_path, assets_url, and assets_path

Throughout your code, you should never hard-code the MODX_CORE_PATH or the MODX_ASSETS_URL.  Give precedence instead to your package's settings with a prefix of "yourpkg.", then fallback to the MODX defaults. For example:

    $core_path = $modx->getOption('mypkg.core_path','',MODX_CORE_PATH);
    require_once($core_path.'components/mypkg/some/file.php');

Or 

    $assets_url = $modx->getOption('mypkg.assets_url','',MODX_ASSETS_URL);
    print '<link rel="stylesheet" href="'.$assets_url.'components/mypkg/stylesheet.css">';
    // or in a Chunk:
    <link rel="stylesheet" href="[[++mypkg.assets_url]]components/mypkg/stylesheet.css">

Be especially vigilant about this if you are using a lot of HTML templates and chunks that reference asset URLs.  You may need to pass this value as a placeholder via [getChunk()](http://rtfm.modx.com/revolution/2.x/developing-in-modx/other-development-resources/class-reference/modx/modx.getchunk) or [parseChunk()](http://rtfm.modx.com/revolution/2.x/developing-in-modx/other-development-resources/class-reference/modx/modx.parsechunk)

### Package Info

Your project's [config.php] should contain all your package's info: this is necessary for successful package building using the "build" command.

### Elements (Templates, Snippets, Chunks, TVs)

Save your elements in your project's core/components/<namespace>/elements/ directory and add [DocBlocks] to each file.  This helps make your code better documented!