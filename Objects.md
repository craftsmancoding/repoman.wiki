## Elements

These are the bread-and-butter of MODX add-ons, and Repoman will see them if they are stored inside your package's core/components/<pkg>/elements directory.  The "elements" directory is special to Repoman: it will parse any documentation blocks (doc-blocks) comments to read attributes.

Use the following conventions:

### Chunks

* **Directory** : elements/chunks/
* **Filename** : anything, e.g. x.tpl, mychunk.chunk.html, zzz.php
* **Contents** : plain text, the main part of the Chunk

Example

    <!--
    @name MyChunk
    @description This is my chunk
    @static true
    -->
    This is my chunk...

### Snippets

* **Directory** : elements/snippets/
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

* **Directory** : elements/plugins/
* **Filename** : anything, e.g. x.tpl, mychunk.template.html, zzz.php
* **Contents** : plain text, the main part of the Template


### Templates

* **Directory** : elements/templates/
* **Filename** : anything, e.g. x.tpl, mychunk.template.html, zzz.php
* **Contents** : plain text, the main part of the Template

Example

    <!--
    @name One-Column
    @description My sample template using Bootstrap
    -->
    <html>
    <head>
      <title>Placeholders here...</title>
      ...etc...

## System Settings

You can add system settings to your package -- if Repoman detects that the setting already exists, its value will not be updated.  Other attributes (such as input type) will be updated. 

Use the following format:

## Custom Manager Pages

Custom Manager Pages (CMPs) are created by both a MODX action and a menu.

## Schema Files

Schema files (defining custom database tables) are parsed by Repoman when the package is first loaded and on demand after that.  This is similar to running "migrate".

## Seed Data

Seed data can be optionally loaded into your tables.