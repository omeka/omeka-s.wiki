# Omeka S

As many of you know, we at the Roy Rosenzweig Center for History and New Media have been busy working on the next generation of Omeka, Omeka S.

Omeka S is different from Omeka Classic (aka, the 2.x series) in several respects, both in conception and in technology stack. 

The two primary conceptual differences are that 1) it aims to be ‘multisite’, fitting the needs of institutions that need to deploy many Omeka sites from one installation, and 2) it aims to have better interoperability with other systems, such as Fedora, DSpace, and Linked Open Data.

More details about the evolving shape of Omeka S can be found on the ["What to expect in Omeka S" page](https://github.com/omeka/omeka-s/wiki/What-to-expect-in-Omeka-S) and in the [README file](https://github.com/omeka/omeka-s/blob/develop/README.md).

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
* Apache
* MySql 5.5.3+ and the MySQL driver for PDO
* PHP 5.6+ (the latest stable version preferred) and the PHP extensions for PDO
* Optional, to create thumbnails: ImageMagick version 6.7.5 or greater, the PHP imagick extension, or the PHP gd extension

### Libraries Used

Omeka uses the following libraries, among others:

* [Zend Framework 3](http://framework.zend.com/)
* [Doctrine 2](http://www.doctrine-project.org/)
* [EasyRdf](http://www.easyrdf.org/)
* [PHPUnit](https://phpunit.de/)
* [jQuery](http://jquery.com/)

## Modules

Modules are available through the [Omeka S add-ons directory](https://omeka.org/s/modules/).