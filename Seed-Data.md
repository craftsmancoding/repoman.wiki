Your Repoman project may need to load records into the database, for example an action and a menu item, some test data, or maybe you need to load up a custom table with values.  MODX stores Elements (Templates, Snippets, and Plugins) as files inside your repository, but all other types of data is treated as "seed data".  The concept of "seeding a database" is something first used (?) by [Ruby on Rails], and it is being used by other frameworks such as (http://edgeguides.rubyonrails.org/migrations.html) [Laravel](http://laravel.com/docs/migrations).  It is a powerful and useful way for you to package data with your MODX extra.

## composer.json

If you are going to use seed data in your project, you need to let Repoman know where to look for it.  

    "extra": {
        "seeds_path": ["model/seeds/"],
    }


## File Naming Convention

The syntax for naming your files containing seed data is this:

`classname[.identifier].php`

For example, if you want to install a MODX page in your project, you would name your file **modResource.php**



## Using Test Data

Repoman lets you define multiple directories for seed data.  This is useful if you want to keep one set of data on hand for production use and another set of data on hand for testing your extra.