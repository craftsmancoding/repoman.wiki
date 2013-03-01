= Repo Man for MODX Revolution =

This package has the following goals:

1. Allow developers of MODX packages to easily store all of a project's files in a single directory so it can be easily version controlled using Git.

2. Implement a logical and extendible folder structure and naming convention that will keep projects organized and thereby prepare local repositories so they may be synced with MODX without the need to install a package.

3. Offer a sync functionality inside a MODX custom manager page (CMP) that will create uncached static elements inside of MODX whose source is the files in your local repository(ies). This will allow developers to focus solely on the files in their repos while they develop.  No more time wasted uploading changes into MODX.
 
4. Make the creation of transport packages as simple as possible via a single unchanging build.transport.php build script.


= Conventions =

The conventions expected by this package attempts to follow the conventions already in common usage amongst other MODX developers.

A repo should contain the following directories:

* _build -- contains the build script and any configuration details about the package, e.g. its name and version.
* assets -- contains any files/directories destined for the assets directory, accessible via http.
* core -- contains any files/directories destined for the MODX core directory.

core

The core directory follows this naming convention: core/components/{package_name}

The subdirectories here are commonly the following:

* controllers
* docs
* elements
* lexicon
* model
* processors

Of interest to the syncing functionality is the elements directory.  This directory is scanned for chunks, snippets, plugins etc. 

Any single file sitting on your computer acts much as a key/value pair: a file has a name and it has its contents; it does not inherently have any additional attributes.  This works well enough for certain types of objects (such as Chunks), but not as well for others (such as TVs).  In order to store more object attributes inside a single file, we rely on conventions in comment blocks.  So the Repo Man package follows conventions similar to PHPDoc (http://en.wikipedia.org/wiki/PHPDoc).  

1. The name of the object is by default the file name (stripped of any extension).
2. The content of the object is by default the contents of the file.
3. Any other attribute should be prepended with the @ symbol and exist within a comment block.

*mychunk.chunk.html*


 <!--
 @name MyChunk
 @description This is my description
 @category My Category
 -->
 Here is the content of my chunk.


The same style of comment block is used inside of Snippets and Plugins -- this should be a familiar syntax to anyone who has used JavaDoc or PHPDoc syntax:

*mysnippet.snippet.php*

 <?php
 /**
 * MySnippet
 *
 * You can describe things normally up here, giving usage examples, the MODX version this 
 * was tested under, etc.  The only thing the sync functionality cares about are the properties
 * defined using the "@" notation.
 *
 * @name MySnippet
 * @description Here is my snippet
 * @static 1
 */
 print 'Hello world!';


Things get slightly more complex when you use Plugins since they require related objects (Events). Notice the @PluginEvents parameter below.  It uses a simple comma-separated list to reference events.

*myplugin.plugin.php*

 <?php
 /**
 * MyPlugin
 *
 * @name MyPlugin
 * @description Plugin to 
 * @category My Package
 * @PluginEvents OnBeforeDocFormSave,OnCacheUpdate
 * @static 1
 */
 print 'Hello world!';

So the simple rendering of the PluginEvents should be obvious: the plugin is tied to those events.  But what if you needed to set more information, e.g. the priority or propertyset?  Then you must define those parameters in one of two ways:

* In-line JSON

* Via a PHP file stored in elements/pluginevents/



== Important things to note: ==

1. Attributes must be on one line: the string is terminated by a newline character.
2. Some attributes are technically integer foreign keys (such as "category"), but strings are allowed for convenience.  In the example above, a category named "My Category" would be created if it did not exist already, and its primary key would be referenced when the actual object was created.
3. HTML comment-blocks are stripped when the packages are created.  These comment blocks exist only in the Git repo and are not deployed.
4. When a local repository is synced, all the elements created inside MODX are static: they reference the master file inside the local repository because that's what you need in order to develop.  If you wish the deployed package to reference a static version of the file, simply declare the @static property in your comment block and set it to 1 (true).  The path to the file when your package is deployed and installed will correctly reference the file inside the MODX core.

For a list of attributes available to all objects, see the modx.mysql.schema.xml.