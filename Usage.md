# Using Dompdf

 - [Using the dompdf class](#using-the-dompdf-class)
 - [Method summary](#method-summary)
 - [Options](#options)
 - [Dompdf API](#dompdf-api)
 - [Embedded PHP support](#embedded-php-support)
 - [Referencing Resources like Images](#referencing-resources-like-images)


## Using the dompdf class
Using the dompdf class directly is fairly straightforward:

### Version 0.8.6 or newer

```php
<?php
// reference the Dompdf namespace
use Dompdf\Dompdf;

// instantiate and use the dompdf class
$dompdf = new Dompdf();
$dompdf->getOptions()->setChroot('/path/to/common/assets-directory');
$dompdf->loadHtml('hello world');

// (Optional) Setup the paper size and orientation
$dompdf->setPaper('A4', 'landscape');

// Render the HTML as PDF
$dompdf->render();

// Output the generated PDF to Browser
$dompdf->stream();
?>
```
More background information about the `chroot` option can be found [here](#security-restrictions-for-local-files).

### Version 0.7.0 until 0.8.5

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

// Output the generated PDF to Browser
$dompdf->stream();
?>
```

### Version 0.6 or older

```php
<?php
// instantiate and use the dompdf class
$dompdf = new Dompdf();
$dompdf->load_html('hello world');

// (Optional) Setup the paper size and orientation
$dompdf->set_paper('A4', 'landscape');

// Render the HTML as PDF
$dompdf->render();

// Output the generated PDF to Browser
$dompdf->stream('document.pdf');
?>
```

## Method summary
**Please note:** The method summary indicates the applicable version (if necessary) and whether or not the specific method has been deprecated for removal in future releases.

### `getOptions`

Get the options as an instance of `Dompdf\Options` which is used as a container for several Dompdf options.

There are two ways to get the options' values
```php
$dompdf->getOptions()->get('defaultFont'); // or
$dompdf->getOptions()->getDefaultFont();
```

The options instance allows you to change the options:
```php
// pass an array of options
$dompdf->getOptions()->set([
    'defaultFont' => 'helvetica',
    'chroot' => '/var/www/myproject/public',
]);

$dompdf->getOptions()->set('defaultFont', 'helvetica');
$dompdf->getOptions()->set('chroot', '/var/www/myproject/public');

// or use the setters directly
$dompdf->getOptions()->setDefaultFont('helvetica');
$dompdf->getOptions()->setChroot('/var/www/myproject/public');
```

### `loadHtml`

Loads an HTML string. Parse errors are stored in the global array
`$_dompdf_warnings`.

Versions prior to 0.7.0 use `load_html`.

Arguments:

 - _string $str_: HTML text to load
 - _string[optional] $encoding_: encoding, if not provided, dompdf will
   try to find it.

### `loadHtmlFile`

Loads an HTML file. Parse errors are stored in the global array
`$_dompdf_warnings`.

Versions prior to 0.7.0 use `load_html_file`.

Arguments:

 - _string $file_: a filename or url to load

### `output`

Returns the PDF as a string. The file will open a download dialog by default. The options parameter controls the output.

Arguments:

 - _array $options_: accepted options are:
   - _compress_ => 1 or 0 - apply content stream compression, this is on
     (1) by default

### `render`

Renders the HTML to PDF.

Arguments: none.

### `setBasePath`

Sets the base path used for external stylesheets and images.

Versions prior to 0.7.0 use `set_base_path`.

Arguments:

 - _string $basePath_: The base path to be used when resolving external
   resources URLs.

### `setPaper`

Sets the paper size & orientation

Versions prior to 0.7.0 use `set_paper`.

Arguments:

 - _string|array $size_: 'letter', 'legal', 'A4', etc.
   See Dompdf\Adapter\CPDF::$PAPER_SIZES
 - _string $orientation_: 'portrait' or 'landscape'

### `stream`

Streams the PDF to the client. The file will open a download dialog by
default. The options parameter controls the output.

Arguments:

 - _string $filename_: the name of the streamed file (without the .pdf extension)
 - _array $options_: accepted options are:
   - 'compress' => 1 or 0 - apply content stream compression, this is on
     (1) by default
   - 'Attachment' => 1 or 0 - if 1, force the browser to open a download
     dialog, on (1) by default

### `setHttpContext`

Applies a stream context to retrieval of assets used in the creation of the PDF. This is applied directly to the third parameter of [PHP's file_get_contents function](http://php.net/manual/en/function.file-get-contents.php).

If you are trying to add images to a PDF and they will not display, and if those images are hosted on a server with a self-signed security certificate or other certificate problems, creating and setting a stream context will be necessary. 

Arguments:

 - _resource $httpContext_: the resource created by [stream_context_create](http://php.net/manual/en/function.stream-context-create.php)

Example:

```php
<?php
use Dompdf\Dompdf;
use Dompdf\Options;
require_once 'dompdf/autoload.inc.php';
$options = new Options();
$options->set('isRemoteEnabled', TRUE);
$dompdf = new Dompdf($options);

$context = stream_context_create([ 
	'ssl' => [ 
		'verify_peer' => FALSE, 
		'verify_peer_name' => FALSE,
		'allow_self_signed'=> TRUE 
	] 
]);
$dompdf->setHttpContext($context);

// ... Finish creating your PDF ...
```


## Options

* `chroot`: dompdf's "chroot"  
Prevents dompdf from accessing system files or other files on the webserver.
All local files opened by dompdf must be in a subdirectory of this directory.
*DO NOT* set it to '/' since this could allow an attacker to use dompdf to
read any files on the server. This should be an absolute path.  
**IMPORTANT**
This setting may increase the risk of system exploit. Do not change
this settings without understanding the consequences.
Default is the root directory of the Dompdf library.

* `rootDir`: The root of your DOMPDF installation

* `tempDir`: The location of a temporary directory.  
The directory specified must be writable by the webserver process.
The temporary directory is required to download remote images and when
using the PFDLib back end.

* `fontDir`: The location of the DOMPDF font directory.  
The location of the directory where DOMPDF will store fonts and font metrics
Note: This directory must exist and be writable by the webserver process.

* `fontCache`: The location of the DOMPDF font cache directory  
This directory contains the cached font metrics for the fonts used by DOMPDF.
This directory can be the same as `$fontDir`  
Note: This directory must exist and be writable by the webserver process.

* `logOutputFile`: Path to file where logs are written to.

* `defaultMediaType`: html target media view which should be rendered into pdf.
List of types and parsing rules for future extensions: http://www.w3.org/TR/REC-html40/types.html
&nbsp;&nbsp;  screen, tty, tv, projection, handheld, print, braille, aural, all
Note: aural is deprecated in CSS 2.1 because it is replaced by speech in CSS 3.
Note, even though the generated pdf file is intended for print output,
the desired content might be different (e.g. screen or projection view of html file).
Therefore allow specification of content here.

* `defaultPaperSize`: The default paper size.  
North America standard is "letter"; other countries generally "a4"
See [`Dompdf\Adapter\CPDF`](https://github.com/dompdf/dompdf/blob/master/src/Adapter/CPDF.php)`::PAPER_SIZES` for valid sizes

* `defaultPaperOrientation`: The default paper orientation. Possible values: `portrait` (=default), `landscape`.

* `defaultFont`: The default font family  
Used if no suitable fonts can be found. This must exist in the font folder.
Default is 'serif'

* `dpi`: Image DPI setting  
This setting determines the default DPI setting for images and fonts. The
DPI may be overridden for inline images by explicitly setting the
image's width & height style attributes (i.e. if the image's native
width is 600 pixels and you specify the image's width as 72 points,
the image will have a DPI of 600 in the rendered PDF.  The DPI of
background images can not be overridden and is controlled entirely
via this parameter.  
For the purposes of DOMPDF, pixels per inch (PPI) = dots per inch (DPI).
If a size in html is given as px (or without unit as image size),
this tells the corresponding size in pt at 72 DPI.
This adjusts the relative sizes to be similar to the rendering of the
html page in a reference browser.  
In pdf, always 1 pt = 1/72 inch  
Default is 96

* `fontHeightRatio`: A ratio applied to the fonts height to be more like browsers' line height  
Default is 1.1

* `isPhpEnabled`: Enable embedded PHP  
If this setting is set to true then DOMPDF will automatically evaluate
embedded PHP contained within <script type="text/php"> ... </script> tags.  
**IMPORTANT**
Enabling this for documents you do not trust (e.g. arbitrary remote html
pages) is a security risk. Embedded scripts are run with the same level of
system access available to dompdf. Set this option to false (recommended)
if you wish to process untrusted documents.  
This setting may increase the risk of system exploit. Default is false.
Do not change this settings without understanding the consequences.

* `isRemoteEnabled`: Enable remote file access  
If this setting is set to true, DOMPDF will access remote sites for
images and CSS files as required.  
**IMPORTANT**
This can be a security risk, in particular in combination with isPhpEnabled and
allowing remote html code to be passed to $dompdf = new DOMPDF(); $dompdf->load_html(...);
This allows anonymous users to download legally doubtful internet content which on
tracing back appears to being downloaded by your server, or allows malicious php code
in remote html pages to be executed by your server with your account privileges.  
This setting may increase the risk of system exploit. Default is false.
Do not change this settings without understanding the consequences.


## Dompdf API

### Canvas

### Callbacks


## Embedded PHP support
Embedded PHP is a mechanism by which a developer can access the 
Canvas API from within the HTML document being rendered.

> Note: Allowing execution of PHP embedded in an HTML document can
> potentially enable exploitation of your system. Please review the 
> [Securing Dompdf](Securing-dompdf) page for more information.
> 
> Due to the security implication of this functionality it will likely 
> be removed in the future. To access the canvas and other underlying 
> functionality we recommend calling the Dompdf API from the PHP script 
> that is utilizing Dompdf instead. See the [Dompdf API](dompdf-api) 
> documentation for more information.

PHP evaluation is controlled by the `\Dompdf\Options::$isPhpEnabled`
configuration option. If it is set to false, then no PHP code is
executed.

Embedded PHP is useful for performing drawing operations on the
underlying PDF class directly. You can do this by embedding PHP code
within `<script type="text/php"> </script>` tags. This code is
evaluated during the rendering phase and you have access to a few
internal objects and operations. In particular, the `$pdf` variable is
the current instance of `Canvas`. Using this object, you can write and
draw directly on the current page. Using the
`Dompdf\Canvas::open_object()`, `Dompdf\Canvas::close_object()`, and
`Dompdf\Canvas::add_object()` methods, you can create text and drawing
objects that appear on every page of your PDF (useful for headers &
footers).

Because embedded script is used to interact with the underlying API 
and not with the HTML document or Dompdf itself you can not `echo` 
content from the script and see it rendered to the PDF.

The following variables are defined for you during PHP execution.

Variable     | Description
--------     | ----- 
$pdf         | the current instance of Canvas
$PAGE_NUM    | the current page number
$PAGE_COUNT  | the total number of pages as of script execution
$fontMetrics | the instance of Dompdf\FontMetrics in use by dompdf

And the following template variables are parsed when using the 
`Dompdf\Canvas::page_text()` method. To use, surround by {curly braces}.

Variable    | Description
--------    | ----- 
PAGE_NUM    | the current page number
PAGE_COUNT  | the total number of pages in the document


Sample embedded script:

```
<html>
  <body>
    <script type="text/php">
      if ( isset($pdf) ) {
        $w = $pdf->get_width();
        $h = $pdf->get_height();
        
        $size = 6;
        $color = array(0,0,0);
        $font = $fontMetrics->getFont("helvetica");
        $font_bold = $fontMetrics->getFont("helvetica", "bold");
        $text_height = $fontMetrics->getFontHeight($font, $size);
        $y = $h - 2 * $text_height - 24;

        // a static object added to every page
        $foot = $pdf->open_object();
        // Draw a line along the bottom
        $pdf->line(16, $y, $w - 16, $y, $color, 1);
        $y += $text_height;
        $pdf->text(16, $y, "Generated by Dompdf", $font, $size, $color);
        $pdf->close_object();
        $pdf->add_object($foot, "all");

        // generated text written to every page after rendering
        $pdf->page_text(550, $y, "Page {PAGE_NUM} of {PAGE_COUNT}", $font, $size, $color);
      }
    </script>
        
    <p>some text</p>
    <p style="page-break-before: always;">some text on a new page</p>
  </body>
</html>
```

Note that the script is at the top of the HTML document. Because 
Dompdf renders content as it is encountered the script-generated 
content should be located at the start of where it should appear in 
the document. The exception are the page_text and page_script method.
These two methods are parsed on every page of the document _after_ 
the HTML has been fully rendered.


## Referencing Resources like Images

How should resources like images be referenced? Think of Dompdf as a web browser. If you load a page into a web browser the same way you load it into Dompdf would the browser be able to view it?

For example, if the source path starts with `content/img/example.jpg` it is relative to the file location. File location depends on how you've loaded the document. If you load it via the web then it's relative to the URL of the page. If you load it via file, then it's relative to the location of the file on the filesystem. If you generate the HTML and feed it to Dompdf then the path is relative to the executing script on the file system.

If you reference the image via a domain you're less likely to run into problems, but make sure your configuration meets the requirements for loading remote images.

#### Security restrictions for local files

If you are referencing files on the local filesystem, make sure that you adjust the `chroot` option correctly. Otherwise DomPDF will **reject** loading the file.

The `chroot` path is set to DomPDF's main folder per default. Usually this has to be changed to the path were your assets are located.

```php
$dompdf = new Dompdf();
$dompdf->getOptions()->getChroot(); // somtheing like '/var/www/myproject/vendor/dompdf/dompdf'

$html = <<<HTML
<!DOCTYPE html>
<html lang="de">
    <body>
        <img src="/var/www/myproject/public/img/logo.png">
    </body>
</html>
HTML;

$dompdf->loadHtml($html);
```

The example above will fail. Because the source of the image is outside of the `chroot` path. You should change the option to something like this:

```php
$dompdf->getOptions()->setChroot('/var/www/myproject/public');
```