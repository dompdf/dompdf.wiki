#Using Dompdf

 - [Using the dompdf class](#using-the-dompdf-class)
 - [Inline PHP support](#inline-php-support)


##Using the dompdf class
Using the dompdf class directly is fairly straightforward:

```php
<?php
// reference the Dompdf namespace
use Dompdf\Dompdf;

// instantiate and use the dompdf class
$dompdf = new Dompdf();
$dompdf->loadHtml('hello world');

// (Optional) Setup the paper size and orientation
$dompdf->setPaper('A4', 'landscape');

// Render the HTML as PDF
$dompdf->render();

// Get the generated PDF file contents
$pdf = $dompdf->output();

// Output the generated PDF to Browser
$dompdf->stream();
?>
```

Below is a summary of the methods available in the dompdf class.


##Method summary
The methods available in the instances of the DOMPDF class are :

### loadHtml
Loads an HTML string. Parse errors are stored in the global array
`$_dompdf_warnings`.

Arguments:

 - _string $str_: HTML text to load
 - _string[optional] $encoding_: encoding, if not provided, dompdf will
   try to find it.

### loadHtmlFile

Loads an HTML file. Parse errors are stored in the global array
`$_dompdf_warnings`.

Arguments:

 - _string $file_: a filename or url to load

### output

Returns the PDF as a string. The file will open a download dialog by default. The options parameter controls the output.

Arguments:

 - _array $options_: accepted options are:
   - _compress_ => 1 or 0 - apply content stream compression, this is on
     (1) by default

### render

Renders the HTML to PDF.

Arguments: none.

### setBasePath

Sets the base path, used for external stylesheets and images.

Arguments:

 - _string $basePath_: The base path to be used when resolving external
   resources URLs.

### setPaper

Sets the paper size & orientation

Arguments:

 - _string|array $size_: 'letter', 'legal', 'A4', etc.
   See CPDF_Adapter::$PAPER_SIZES
 - _string $orientation_: 'portrait' or 'landscape'

### stream

Streams the PDF to the client. The file will open a download dialog by
default. The options parameter controls the output.

Arguments:

 - _string $filename_: the name of the streamed file
 - _array $options_: accepted options are:
   - 'compress' => 1 or 0 - apply content stream compression, this is on
     (1) by default
   - 'Attachment' => 1 or 0 - if 1, force the browser to open a download
     dialog, on (1) by default


###Embedded PHP support

All PHP evaluation is controlled by the `\Dompdf\Options::$isPhpEnabled`
configuration option. If it is set to false, then no PHP code is
executed.

Embedded PHP is useful for performing drawing operations on the
underlying PDF class directly. You can do this by embedding PHP code
within `<script type="text/php"> </script>` tags. This code is
evaluated during the rendering phase and you have access to a few
internal objects and operations. In particular, the `$pdf` variable is
the current instance of `Canvas`. Using this object, you can write and
draw directly on the current page. Using the
`\Dompdf\Canvas::open_object()`, `\Dompdf\Canvas::close_object()`, and
`\Dompdf\Canvas::add_object()` methods, you can create text and drawing
objects that appear on every page of your PDF (useful for headers &
footers).

The following variables are defined for you during the second pass of
PHP execution:

Variable    | Description
--------    | ----- 
$pdf        | the current instance of Canvas
$PAGE_NUM   | the current page number
$PAGE_COUNT | the total number of pages in the document

For more complete documentation of the Canvas API, see the API documentation.