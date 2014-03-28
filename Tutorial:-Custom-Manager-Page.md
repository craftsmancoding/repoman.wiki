In this tutorial, we'll use Repoman to create a MODX Extra that adds a custom menu page to the MODX manager.

## Difficulties 

Before we dive in, you should know a bit of the backstory here. There are several troublesome areas in MODX Revolution when it comes to making your own custom manager pages (CMP's). Here are the main stumbling blocks:

* The Nature of Namespaces
* MODX Manager Controllers
* MODX Actions
* Ext JS

I'll discuss these briefly so you can wrap your head around the how and why we do things the way we do.

### Namespaces

A MODX "namespace" isn't the same as a PHP namespace.  A MODX namespace does uniquely identify a path where your extra lives, but _it also defines where manager controllers live_.  This is important because we'll soon be creating manager controllers!  

For example, if your namespace is defined with a path of /html/core/components/your_pkg/controllers/, that's where you will put your MODX manager controller classes.

Repoman relies on the *controllers_dir* setting in your [composer.json](https://github.com/craftsmancoding/repoman/wiki/composer.json).  The default is "controllers/".

### Manager Controllers

The architecture for MODX manager controllers predates autoloading, so their classnames are unwieldy and they are not thoroughly documented. We'll stick to what you need to know:

1. Your controllers handle requests in the manager, so the page you see when you click on one menu item is handled by one controller (i.e. an action mapped to a controller).  If you navigate to another page in the MODX manager menu, its generation is handled by a different controller.  I.e. 1 controller per action.

2. The controllers are not simply files like "my-cmp.php", they are PHP classes.  In MVC frameworks, it's more common to have one controller class handle many virtual pages by defining multiple methods, but unless you customize things a bit, it's one page per class.

3. The PHP classes have attributes (class variables) that define the behavior of the page that a controller.  The following are important for determining how a page renders:

    public $loadHeader = true;
    public $loadFooter = true;
    public $loadBaseJavascript = true;

If you set these to false, you can have a manager controller that outputs only naked data (e.g. JSON consumed by an Ajax call).  The default is to include the MODX manager headers/footers/etc.

4. The manager controller classes extend the abstract *modExtraManagerController* class.  You will often implement the following functions:

* process()
* getPageTitle()
* loadCustomCssJs()
* getTemplateFile()
* checkPermissions()

You'll see how we use these bits later on, but now you know at least a bit about what to expect inside a MODX manager controller.

### MODX Actions (modAction)

MODX actions are what define controllers.  Although you may have lots of controller classes in your project, MODX won't be aware of them until you create some actions in the database.

Repoman defines actions as seed data, usually defined as files stored inside of model/seeds/.  An action file must be named *modAction[.identifier].php*.  Here is an example:

    <?php
    /**
     * This action defines a controller that handles querying for a resource's children.
     */
    return array (
        //'action' => 0, // Omit this so that it will inherit from the related object
        'namespace' => 'lunchbox',
        'controller' => 'index',
        'haslayout' => 0,
        'lang_topics' => 'lunchbox:default',
        'assets' => '',
        'help_url' =>  '',
    );
    /*EOF*/

If the namespace's path is defined as /html/core/components/your_pkg/controllers/, then this action will look for a controller class with a file name of /html/core/components/your_pkg/controllers/index.class.php and a classname of *IndexManagerController*.  

Generally, you don't want to define an action that uses a controller with a slash in the name because it results in weirder classnames which are redundant given the file paths.

### Ext JS

In some cases (primarily with Custom Resource Classes), you will need to use Ext JS in order to extend and override existing MODX manager functionality.  Ext JS is a hugely steep learning curve, so avoid it if you can.

--------------------------------------------