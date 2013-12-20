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
        'package_name' => '',
        'package_name_lower' => '',
        'description' => '',
        'version' => '1.0.0',
        'release' => '',
        'author_name' => '',
        'author_email' => '',
        'author_site' => 'Craftsman Coding',    
        'author_url' => '',
        'documentation_url' => 'https://github.com/craftsmancoding/survey/wiki',
        'repo_url' => '',
        'copyright' => '2013',
    );
    /*EOF*/

## Attributes

* package_name -- The name of your package.  Defaults to the package_name_lower
* package_name_lower -- all lowercase, no spaces. Alphanumeric characters and underscores only. Defaults to the name of the parent folder containing the repo.
* version - always 3 numbers following the MODX standard: major-version.minor-version.patch  
* release - optional string descriptor, e.g. beta, rc, dev, pl. See http://php.net/version_compare
* author_name  
* author_email
* author_site - the name of the site (not the url)
* author_url - the url of the author's website including http://
* documentation_url - the url of the page containing documentation about your package.
* repo_url - url where the versioned code can be viewed downloaded (e.g. github)
* copyright - 4 digit year

* docblocks_reqd - if true, elements without documentation blocks (docblox) will not be imported as MODX objects
