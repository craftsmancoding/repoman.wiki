# Installation

## Screencast: Installing Repoman

<a href="https://www.youtube.com/watch?v=WPl-KlBYsq8&feature=youtu.be" target="_blank"><img src="http://img.youtube.com/vi/WPl-KlBYsq8/0.jpg" 
alt="Query Overview" width="480" height="360" border="10" /></a>

## Via MODX Package Manager

This is the usual thing: download the package from the MODX site and install it.

## Via the Command Line


You can install Repoman via the standard MODx package manager, or you can install Repoman via Repoman (yes, some dog-fooding is possible here).

1. Clone the Repoman repository from https://github.com/craftsmancoding/repoman to a dedicated directory inside your MODX web root, e.g. "mypackages"
2. Run "composer install" on your new repository to pull in the package dependencies.
3. Run the command-line repoman tool on the repoman/ directory, e.g. 


    php repoman install /home/myuser/public_html/mypackages/
    


## Troubleshooting

On MAMP environments, you must link "php" to the MAMP version of PHP, not to the native Mac version.  
Due to permissions issues, you may also need to run the commands as an admin user using "sudo", e.g.

    su - admin
    cd /path/to/modx/repos/repoman
    sudo composer install
    sudo php repoman install .

For this reason, it is recommended that you use Vagrant or some other emulated environment to avoid these headaches, e.g. http://laravel.com/docs/4.2/homestead