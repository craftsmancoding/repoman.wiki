Let's do a review of using MODX Elements with Repoman and let's take things a little bit further by demonstrating how to add Properties to your elements.

For example, you can create a Snippet by saving a file to your repo's `elements/snippets/` directory, e.g. `elements/snippets/RandomNumber.php`:

````
<?php
/**
 * @name RandomNumber
 * @description Selects a random number
 */
return rand(1,10);
/*EOF*/
````

When you run the [[install]] command, this Snippet will get installed into your MODX instance.

## Properties

You can add properties to your Element (i.e to your Snippet, Chunk, or Template) simply by declaring them in your DocBlock.  Properties rely on the `@param` declaration.

````
<?php
/**
 * @name RandomNumber
 * @description Selects a random number
 *
 * @param textfield $max Maximum number allowed. default=10
 */
return rand(1,$max);
````

Here we have defined a basic text field and set a default value of 10.  This is not strict PHPDoc syntax, but it is easy to read and follow.

WARNING: The `@param` definition must fit on one line: no returns.

You can also define lists of options for any property.

````
<?php
/**
 * @name Greeting
 * @description Prints a greeting
 *
 * @param textfield $name Name of person being greeted.
 * @param list $salutation Mr/Mrs/Ms default=mr options={"mr":"Mr.","mrs":"Mrs.","ms":"Ms.","miss":"Miss"}
 */
return rand(1,$max);
````

The "options" are a JSON array, corresponding to the stored value : visible text.

Any time you change the properties of your Snippet, you must run `repoman update`.  Unlike changes to the main content block which is handled by MODX because it includes the file, the properties are only parsed during an [[install]] or [[update]] operation.

## Property Sets

Property sets can be handled as regular [[Seed-Data]].  Define a seed object file for the `modPropertySet` class, e.g. named `model/seeds/modPropertySet.php` and containing keys for "name","description", and an array of "properties".

````
<?php
return array(
    array(
        'name' => 'MyPropertySet',
        'description' => 'Example here',
        'properties' => array(
            array(
                'name' => 'includeTVs',
                'desc' => 'Indicates if TemplateVar values should be included',
                'type' => 'combo-boolean',
                'options' => '',
                'value' => false,
            ),
        )
);
/*EOF*/
````


## See Also 

http://rtfm.modx.com/revolution/2.x/making-sites-with-modx/customizing-content/properties-and-property-sets