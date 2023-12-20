# Omeka S

Omeka S is different from Omeka Classic (aka, the 3.x series) in several respects, both in conception and in technology stack. 

The severa; primary conceptual differences are that 1) it aims to be ‘multisite’, fitting the needs of institutions that need to deploy many Omeka sites from one installation, 2)the platform is designed to make the publication of linked data easy, and 3) it aims to have better interoperability with other systems, such as Fedora, DSpace, and data repositories.

## End User Information

The [End User Documentation](https://github.com/omeka/omeka-s-enduser) has its own [section](https://omeka.org/s/docs/user-manual/) on the Omeka S site.

## Developer Documentation

See the [developer documentation](https://omeka.org/s/docs/developer/).

Developers will also be interested in browsing the code for Omeka S modules in the [modules organization](https://github.com/omeka-s-modules).

## Releases

Current packaged releases of Omeka S are available on the [releases page](https://github.com/omeka/omeka-s/releases).


## Technology Stack

The technology stack requirements for Omeka S move to significantly more contemporary practices and technologies.

### Requirements
* Linux
* [Apache](https://www.apache.org/) (with [AllowOverride](https://httpd.apache.org/docs/2.4/mod/core.html#allowoverride) set to "All" and [mod_rewrite](http://httpd.apache.org/docs/current/mod/mod_rewrite.html) enabled)
* [MySQL](https://www.mysql.com/) 5.7.9+ (or [MariaDB](https://mariadb.org/) 10.2.6+)
* [PHP](https://www.php.net/) 7.4+ (latest stable version preferred, with [PDO](http://php.net/manual/en/intro.pdo.php), [pdo_mysql](http://php.net/manual/en/ref.pdo-mysql.php), and [xml](http://php.net/manual/en/intro.xml.php) extensions installed)

#### Generating thumbnails

The default library for generating thumbnails is [ImageMagick](https://imagemagick.org/index.php), at least version 6.7.5. Older versions will not correctly produce thumbnails. For alternative thumbnail options, see the [user manual](https://omeka.org/s/docs/user-manual/configuration/#thumbnails).

### Libraries Used

Omeka S uses the following libraries, among others:

* [Zend Framework 3](http://framework.zend.com/)
* [Doctrine 2](http://www.doctrine-project.org/)
* [EasyRdf](http://www.easyrdf.org/)
* [PHPUnit](https://phpunit.de/)
* [jQuery](http://jquery.com/)

## Modules

Modules are available through the [Omeka S add-ons directory](https://omeka.org/s/modules/).