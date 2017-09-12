# Installing DOMPDF with Composer

 1. Ensure [Composer](http://getcomposer.org/) is
    [installed](http://getcomposer.org/doc/00-intro.md) on your system.
 2. Create a file named
    [composer.json](http://getcomposer.org/doc/01-basic-usage.md#composer-json-project-setup),
    and add the [Dompdf](https://packagist.org/packages/dompdf/dompdf)
    package:

    ```json
    {
        "require": {
            "dompdf/dompdf": "dev-master"
        }
    }
    ```
    
 3. From a shell, `cd` into your project folder and run `composer update`.
    This should install Dompdf and the dependencies
    [`php-font-lib`](https://packagist.org/packages/phenx/php-font-lib)
    and (starting with version 0.7.0)
    [`php-svg-lib`](https://packagist.org/packages/phenx/php-svg-lib)
    into the `vendor` directory.

## Sample PHP
Time to write some PHP! We'll use
[Composer Autoloading](http://getcomposer.org/doc/01-basic-usage.md#autoloading).
Here's some boilerplate to get you started:

### dompdf 0.7.0 or newer

```php
<?php

// Composer's auto-loading functionality
require "vendor/autoload.php";

use Dompdf\Dompdf;

//generate some PDFs!
$dompdf = new DOMPDF();  //if you use namespaces you may use new \DOMPDF()
$dompdf->loadHtml($html);
$dompdf->render();
$dompdf->stream("sample.pdf", array("Attachment"=>0));
```

### dompdf 0.6 family
```php
<?php

// Composer's auto-loading functionality
require "vendor/autoload.php";

// inhibit DOMPDF's auto-loader
define('DOMPDF_ENABLE_AUTOLOAD', false);

//include the DOMPDF config file (required)
require 'vendor/dompdf/dompdf/dompdf_config.inc.php';

//if you get errors about missing classes please also add:
require_once('vendor/dompdf/dompdf/include/autoload.inc.php');

//generate some PDFs!
$dompdf = new DOMPDF();  //if you use namespaces you may use new \DOMPDF()
$dompdf->load_html($html);
$dompdf->render();
$dompdf->stream("sample.pdf", array("Attachment"=>0));
```
