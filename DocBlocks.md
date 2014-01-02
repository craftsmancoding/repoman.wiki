Inside Repoman, "DockBlocks" refer to blocks of documentation, the syntax loosely following those used in [PHPDoc](http://en.wikipedia.org/wiki/PHPDoc#DocBlock).  These blocks are comments in your PHP code (or in your HTML) that use "@" to denote object properties, for example:

    <?php
    /**
     * @name MySnippet
     * @description This is my snippet
     * @static true
     */


Although thorough documentation of your files is encouraged, DocBlocks have a special function only inside MODX Elements: Snippets, Chunks, Templates (and TVs).  When you create a new file inside your repo and you add a DocBlock to it, Repoman can read the DocBlock and import the file as a MODX object.  This saves time and it ensures that your Elements have better documentation.

## Conventions

Only the _first_ comment block is considered when DocBlocks are parsed by Repoman, and certain standard DocBlock parameters are ignored (e.g. @param, @return, @author). 

Other than that, any valid object attribute may be specified, e.g. @property_preprocess for a Snippet or @templatename for a Template.  The most common attributes are shown below.

### Chunks

* **Directory** : core/components/<pkg>/elements/chunks/
* **Filename** : anything, e.g. x.tpl, mychunk.chunk.html, zzz.php

Example

    <!--
    @name MyChunk
    @description This is my chunk
    @static true
    -->
    This is my chunk...

### Snippets

* **Directory** : core/components/<pkg>/elements/snippets/
* **Filename** : .php files
* **Contents** : PHP code

Example

    <?php
    /**
     * @name MySnippet
     * @description This is my snippet
     * @static true
     */
    return 'Hello world...';


### Plugins

* **Directory** : core/components/<pkg>/elements/plugins/
* **Filename** : anything, e.g. x.tpl, mychunk.template.html, zzz.php

Example 

    /**
     * @name Bloodline
     * @description Add ?BLOODLINE=1 to your URLs to trigger verbose info to help debug problems, profile speed   issues, and quickly find page components.
     * @events OnLoadWebDocument

The @events attribute is special: you can include a comma-separated list of events that the Plugin should be attached to.

### Templates

* **Directory** : core/components/<pkg>/elements/templates/
* **Filename** : anything, e.g. x.tpl, mychunk.template.html, zzz.php

Example

    <!--
    @templatename One-Column
    @description My sample template using Bootstrap
    -->
    <html>
    <head>
      <title>&#91;&#91;*pagetitle&#93;&#93;</title>
      ...etc...

Remember that templates use the "templatename" attribute, not the "name" attribute!