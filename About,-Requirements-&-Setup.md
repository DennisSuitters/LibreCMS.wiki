LibreCMS is Built utilising [PHP](http://php.net/), PDO, [jQuery](http://jquery.com/), [Bootstrap](http://getbootstrap.com/), and [LibreICONS](https://github.com/StudioJunkyard/LibreICONS).

LibreCMS originally came about from the need of producing Website's for our client's, and not wanting to recreate similar backends for each client that usually end up doing very similar things.

First incarnations were written using PHP, MySQL, jQuery, and our own custom CSS. This latest incarnation now uses Bootstrap for Administration styling but is capable of using any FrontEnd CSS Framework, and even any Javascript Framework.

###REQUIREMENTS:
LibreCMS has been written to be as server friendly as possible but does have a few requirements which must be met before it will work correctly.

LibreCMS should run on any server that supports PHP and PDO. At this time LibreCMS has only been tested with Apache and nGinx on both Local and Live Server setups. LibreCMS has NOT been tested, to our knowledge, with Microsoft's IIS. If you have tried using LibreCMS with IIS, please let us know so we can confirm or fix issues.

Here's a rundown of requirements:
 * PHP 7 or higher (7.2 recommended)
 * PDO PHP Extension Installed and Enabled
 * A Database compatible with PDO
 * mod_rewrite Installed and Enabled
 * GD-Image Installed and Enabled
 * EXIF Functions Installed and Enabled, though LibreCMS will run without EXIF functions, it'll just make life a little easier with it.

###INSTALLATION:
- Transfer the files to where your site is hosted.
- Set the File and Folder Permissions, we recommend 0755.
- Make sure that "core/config.ini" doesn't exist. If so, simply delete it.
- Create a PDO compatible Database, we usually use PHPMyAdmin and MySQL. Take note of the Database Name, Username, and Password.
- Open the URL of your site.
- This makes sure that the Installer Imports the Database.
- Edit the other options in the Sections.
- Follow the rest of the on-page instructions.
