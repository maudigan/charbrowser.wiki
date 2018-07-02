# Installation

For a quick installation, download the files and put them in a folder on your webserver. Once in place you create the config.php file by renaming the config.template file and then following the instructions in the new config.php. That's it.

### Requirements

* PHP server running PHP 5.0 or greater
* GD Graphics Library (optional)
* MySQL database with the [EQEmu](https://github.com/EQEmu/Server) database installed. 

_Note: Databases other than MySQL are possible but it will require customzation of ./include/db.php_

### Installation

Create a navigable folder on your webserver: e.g, _MySite.com/CharBrowser/_.

Download the CharBrowser project and place the files in this new directory, e.g, _MySite.com/CharBrowser/index.php_.

Rename the ./include/config.template to ./include/config.php. This is the file that permits you to tell CharBrowser how to connect to your database. There are also additional configuration options covered in the [Configuration](https://github.com/maudigan/charbrowser/wiki/Configuration) section.

You users should now be able to navigate to _MySite.com/CharBrowser/index.php_ and start using the tool.

### Update

Updating the tool is simple. You just do a git to the target directory, or paste the new files over the old files. The config file from GitHub will have a .template extension so it won't overwrite your customized config.php. Occasionally options in the config file _will_ change, so ideally you would recreate the file each time from the template. I try to keep that in mind and not make modifications that will mess things up if you skip that step.
