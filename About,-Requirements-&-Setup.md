[[images/librecms.png]]  
is a **Free** Open Source Content Management System.

Built utilising [PHP](http://php.net/), PDO, [jQuery](http://jquery.com/), [Bootstrap](http://getbootstrap.com/), and [LibreICONS](https://github.com/StudioJunkyard/LibreICONS).

LibreCMS came about originally for the need of producing Website's for [StudioJunkyard](http://studiojunkyard.com/) client's, and not wanting to recreate similar backends for each client that usually end up doing the same things.

First incarnations were written using PHP, MySQL, jQuery, and our own custom CSS. This latest incarnation now uses Bootstrap for Administration styling, but is capable of using any FrontEnd CSS Framework, and even any Javascript Framework.

####REQUIREMENTS:
LibreCMS has been written to be as server friendly as possible, but does have a few requirements which must be met before it will work correctly.

LibreCMS, should run on any server that supports PHP and PDO. At this time LibreCMS has only been tested with Apache, and nGinx on both Local and Live Server setups. LibreCMS has NOT been tested, to our knowledge, with Microsoft's IIS. If you have tried using LibreCMS with IIS, please let us know so we can confirm or fix issue's.

Here's a rundown of requirement's:
 * PHP 5.5.9 or higher
 * PDO PHP Extension Installed and Enabled
 * A Database compatible with PDO
 * mod_rewrite Installed and Enabled
 * GD-Image Installed and Enabled
 * EXIF Functions Installed and Enabled, though LibreCMS will run with EXIF, it'll just make life a little easier with it.

####INSTALLATION:
Installing LibreCMS, is very easy, and can be done two ways:

1. Transfer the files to where your site is hosted.
2. Create a PDO compatible Database, we usually use PHPMyAdmin and MySQL, and import the "libre.sql" file found in the "core/" folder. Take note of the Database Name, Username, and Password.
3. Here is where you can choose how you want to do your install.
3.1 Open the URL of your site. LibreCMS will detect either if the "core/config.ini" file exists, or contains information that fails the Database Connection, and take you to an Installation Page. The Installation Page will check if the Requirements for LibreCMS are available or set in your servers configuration.
3.2 Edit the file "core/config.ini". Change "driver" if your using a Database system other than MySQL. Change "schema" to the Database Name you chose. Change "username" to the Username you chose, and "password" to your chosen Password. Then edit the URL option to reflect your current domain folder if your using LibreCMS in a folder other than the default domain folder.
4. Change file permissions to read only, usually 0644 for all folders except "media/"" and it's subfolders, it should be 0755.
5. Login to LibreCMS using "admin/admin" (if you used the 3.2 method above), or the "username/password" you choose using the 3.1 step above, as the Username/Password, and change the Password and/or the Username. You can optionally add accounts, and set their Rank to create other Administration accounts.
6. Start adding content, and editing other site paramaters in the Preferences page.
