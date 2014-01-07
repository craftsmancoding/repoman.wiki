Repoman relies on a config.php file at the root of your repository.

## Sample

Here is a sample config with the most common attributes:

    <?php
    /**
     * Configuration details about this package.
     *
     * This file is used by Repoman to build and install this package.
     * https://github.com/craftsmancoding/repoman
     */
    return array(
        'package_name' => 'Survey',
        'namespace' => 'survey',
        'description' => 'Create and administer surveys and questionnaires with any number of questions.',
        'version' => '1.0.0',
        'release' => 'beta',
        'author_name' => 'Everett Griffiths',
        'author_email' => 'everett@craftsmancoding.com',
        'author_site' => 'Craftsman Coding',    
        'author_url' => 'http://craftsmancoding.com/',
        'documentation_url' => 'https://github.com/craftsmancoding/survey/wiki',
        'repo_url' => 'https://github.com/craftsmancoding/survey/',
        'copyright' => '2014',
        'category' => 'Survey',
    );
    /*EOF*/
## Attributes

* **package_name** - (string) The name of your package.  Defaults to the package_name_lower
* **package_name_lower** - (string) all lowercase, no spaces. Alphanumeric characters and underscores only. Defaults to the name of the parent folder containing the repo.
* **version** - (string) always 3 numbers following the MODX standard: major-version.minor-version.patch  
* **release** - (string) optional descriptor, e.g. beta, rc, dev, pl. See http://php.net/version_compare
* **author_name** - (string) 
* **author_email** - (string)
* **author_site** - (string) the name of the site (not the url)
* **author_url** - (string) the url of the author's website including http://
* **documentation_url** - (string) the url of the page containing documentation about your package.
* **repo_url** - (string) url where the versioned code can be viewed downloaded (e.g. github)
* **copyright** - (string) 4 digit year or any blurb to appear in copyright notices about your package. Default: the current year.

* **docblocks_reqd** - (boolean) if true, elements without documentation blocks (docblocks) will not be imported as MODX objects.  Default: false.
* **import_docs** - (array) list of basenames of documentation pages (in the docs/ folder) to include when building the package.  Default behavior is to include all .txt and .html files in the docs/ folder. Modify this only if you are creating additional documentation files in the docs/ directory which you do not want to display to the users on installation.