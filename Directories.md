The way you structure the directories in your repository is important.  Here are the big 3 primary directories:


h3. assets/

"Assets" denotes any web-accessible file, e.g. CSS, Javascript, or images, so some projects don't even need it.  The assets folder will usually look like this: `assets/components/<namespace>/` where you substitute your project's unique namespace into the folder structure.

h3. core/

"Core" denotes any file that is _not_ web-accessible.  In fact, your MODX core directory can live outside of your HTML web-root and no HTTP requests to it should be allowed.

h3. _build/

The `_build` directory is used on many existing MODX projects: it represents a "construction zone" where traditionally the customized build scripts and their components live.  In Repoman, the `_build` directory is not strictly necessary because Repoman itself has the code to perform the package building, however some projects may wish to keep the `_build` directory around for historical reasons.  The `_build` directory does have a legitimate use when you want to "private" testing data (such as seed data used in development).  It's a place where you can put files that are only relevant to developers and any files inside the `_build` directory will stay out of package.


h2. Structure

This structure makes it easy to copy your repository's files into the existing MODX file structure, and it also makes it easy for your code to reuse variables.

Instead of 

    require_once MODX_CORE_PATH .'components/my_pkg/file.php';

You intercept these references with a System Setting that Repoman creates for compatibility with your dev environments:

    $core_path = $modx->get('my_pkg.core_path', '', MODX_CORE_PATH);
    require_once $core_path .'components/my_pkg/file.php';

h3. Advanced Customization

You may recognize that the above paths are simply a convention, and you can easily customize them.