Technically, MODX transport packages use [validators](http://rtfm.modx.com/revolution/2.x/developing-in-modx/advanced-development/package-management/transport-packages#TransportPackages-AValidator) to test the validity of an individual component part before adding it to a package, but that is a degree of fine-grained control that many development scenarios do not require.

To simplify things, Repoman refers to validators simply as "tests", and instead of testing individual components, the Repoman build script uses a global validator to test the environment prior to package installation.  If your tests fail, the package will not be installed.

## Examples of Tests

Here are some practical examples of tests you might want to run before blindly installing your package on an unsuspecting user:

* Test the version of PHP used
* Test the version of MODX 
* Test for certain PHP modules
* Test whether certain MODX elements exist already so you can avoid a conflict

## Files

If your package needs to use tests, save them inside the `core/components/<namespace>/tests/` directory.  The tests follow a naming convention similar to migrations, but in practice, the most common scenario would be to add tests only to the `tests/install.php` file.  You can, however, execute tests when a package is upgraded.

* **install.php** - this should contain tests that are run when the package are first installed
* **2.0.0.php** - this would contain tests to be run when the package is upgraded from a previous version to version 2.0.0.

