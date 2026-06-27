# Using Dompdf

 - [Using the dompdf class](#using-the-dompdf-class)
 - [Method summary](#method-summary)
 - [Options](#options)
 - [Dompdf API](#dompdf-api)
 - [Embedded PHP support](#embedded-php-support)
 - [Resource References and URI Validation](#resource-references-and-uri-validation)


## Using the dompdf class
Using the dompdf class directly is fairly straightforward.
You can decide use Dompdf own way to stream the file from server to client or decide to return the pdf encoded content to build your own response to return from you controller, for example.

### Custom response way - for frameworks or ResponseInterface implementations

```php
<?php

// reference the Dompdf namespace
use Dompdf\Dompdf;

// instantiate and use the dompdf class to render html to pdf
$domPDF = new Dompdf();
$domPDF->loadHtml('<h1>Hello World!</h1>');
$domPDF->setPaper('A4', 'landscape');
$domPDF->render();

// get the pdf encoded content string
$pdfEncodedContent = $domPDF->output();

// use the pdf encoded content string to build the response to client

/** @var Psr\Http\Message\ResponseInterface $streamInterface */
$streamInterface->write($pdfEncodedContent);

/** @var Psr\Http\Message\StreamInterface $responseInterface */
$responseInterface->withStatus(200)
	->withHeader('Content-Type', 'application/pdf')
	->withHeader('Content-Disposition', 'attachment; filename="download.pdf"')
	->withHeader('Content-Length', (string) strlen($pdfEncodedContent))
	->withBody($streamInterface);
```

### Dompdf own way response

#### Version 0.8.6 or newer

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
More background information about the `chroot` option can be found at [options](#options).

#### Version 0.7.0 until 0.8.5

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

#### Version 0.6 or older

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

Sets the base path used for resources references when a relative path is specified.
This path is not used for resources references that specify an absolute path (a path that begins with a "/").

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

* `allowedProtocols`: Protocols and validation rules for resource URIs  
An array of the format ["protocol://" => ["rules" => [callable]], ...]
(see the [Validating resource URIs](#validating-resource-uris) 
section for details on validation rules). Default rules apply for the 
file, http(s), and phar protocols when none are specified.  
Note: Full protocol support is not guaranteed for the allowed protocols.

* `allowedRemoteHosts`: Array of host names from which remote resources may
be retrieved. Used by the built-in resource validation for the HTTP protocol.

* `artifactPathValidation`: A callable accepting two string arguments
(path and option name) which is used to validate that an artifact
path (temp and font directories, log file path) is valid. The default
validation disallows PHAR:// paths. Mostly useful in multi-tenant
configurations.

* `chroot`: dompdf's "chroot"  
Utilized by the file:// protocol validation rule to define the directories
from which dompdf may access files on the local filesystem.
All local files opened by dompdf must be in a subdirectory of this directory.
*DO NOT* set it to '/' since this could allow an attacker to use dompdf to
read any files on the server. This should be an absolute path.  
**IMPORTANT**
This setting may increase the risk of system exploit. Do not change
this settings without understanding the consequences.
Default is the root directory of the Dompdf library.

* `defaultFont`: The default font family  
Used if no suitable fonts can be found. This must exist in the font folder.
Default is 'serif'

* `defaultMediaType`: The default CSS media type targeted by Dompdf.  
Styles targeted to this media type are applied to the document. This 
is on top of the media types that are always applied: all, static, 
visual, bitmap, paged, dompdf (custom media type for Dompdf).

* `defaultPaperSize`: The default paper size.  
North America standard is "letter"; other countries generally "a4"
See [`Dompdf\Adapter\CPDF`](https://github.com/dompdf/dompdf/blob/master/src/Adapter/CPDF.php)`::PAPER_SIZES` for valid sizes

* `defaultPaperOrientation`: The default paper orientation. Possible values: `portrait` (=default), `landscape`.

* `dpi`: DPI setting  
This setting determines the DPI setting used to translate virtual 
unit density (e.g. PX per inch) to PDF unit density (PT per inch).
For the purposes of DOMPDF, pixels per inch (PPI) = dots per inch (DPI).
In PDF documents 1 pt = 1/72 inch, equivalent to a DPI of 72.
The default DPI is currently set to 96 to better emulate browser resolution.
Note: The DPI currently directly impacts background image resolution, which
is always set to match the DPI setting. Resolution of images placed via IMG
element is dependent on the image type. JPG images are placed as-is and so the
resolution is based on the natural size of the image and its size in the
document (e.g., a 600 pixel-wide image sized 72 PT in the document will have
a DPI of 600 in the rendered PDF). PNG images are likely to be resampled
to the HTML dimensions due to processing requirements.

* `fontCache`: The location of the DOMPDF font cache directory  
This directory contains the cached font metrics for the fonts used by DOMPDF.
This directory can be the same as `fontDir`.
Note: This directory must exist and be writable by the webserver process.

* `fontDir`: The location of the DOMPDF font directory.  
The location of the directory where DOMPDF will store fonts and font metrics
Note: This directory must exist and be writable by the webserver process.

* `fontHeightRatio`: A ratio applied to the fonts height to be more like
browsers' line height. Default is 1.1

* `httpContext`: HTTP context configuration used when accessing resources via
the HTTP protocol. Accepts either a context resource, or an array of options
accepted by the `stream_context_create` function.

* `isFontSubsettingEnabled`: Determines whether or not fonts are subsetted 
prior to embedding in the PDF document. Defaults to true.

* `isJavascriptEnabled`: Embed Javascript in the PDF, i.e. PDF scripting.
Note: This _does not_ enable Dompdf to parse Javascript like a web browser.

* `isPdfAEnabled`: Enable PDF/A-3b compliance mode
Dompdf will enable PDF/A compliance mode in the backend PDF generating library
(CPDF, PDFLib). Dompdf does not perform checks to ensure the input will produce
a compatible PDF.
Read the [PDF/A support documentation](https://github.com/dompdf/dompdf/wiki/PDFA-Support)
for more details.

* `isPhpEnabled`: Enable embedded PHP  
If this setting is set to true then DOMPDF will automatically evaluate
embedded PHP contained within <script type="text/php"> ... </script> tags.
Default is false  
**IMPORTANT** Enabling this for documents you do not trust (e.g. arbitrary 
remote html pages or user-supplied content) is a security risk. Embedded 
scripts are run with the same level of system access available to dompdf, 
increasing the risk of system exploit.

* `isRemoteEnabled`: Enable remote file access  
If this setting is set to true, DOMPDF will access images and CSS files 
hosted through web-based protocols.

* `logOutputFile`: Path to file where log messages are written. Read the
[Troubleshooting Dompdf](https://github.com/dompdf/dompdf/wiki/Troubleshooting-Dompdf)
page for information on what information can be logged.

* `pdfBackend`: Determines which backend is used to generate the output.
Supports cpdf, pdflib, or gd (for image output). Defaults to cpdf.

* `pdfLibLicense`: License key, required when using PDFLib to enable full
product functionality and remove the watermark.

* `rootDir`: The root of your DOMPDF installation

* `tempDir`: The location of a temporary directory.  
The directory specified must be writable by the webserver process.
The temporary directory is required to download remote images and when
using the PDFLib back end.


## Dompdf API

Follows is a highlight of commonly used methods from the Dompdf API.
<!-- Generated documentation for the full API can be found {{here}}. -->

### Canvas

The Canvas is Dompdf's API for interacting with the underlying 
library that writes to the specific output format (Cpdf, PDFLib, GD). 
This API allows you to perform drawing operations directly to the 
output, bypassing the HTML/CSS rendering engine.

The following is a sampling of the methods defined by the API:

#### `image`
Adds an image at the specified x and y coordinates with the
given width and height.
* _string $img_: the path to the image
* _float $x_: x position from the top left of the document in PT
* _float $y_: y position from the top left of the document in PT
* _int $w_: width of the image in the document in PT
* _int $h_: height of the image in the document in PT
* _string $resolution_: The resolution of the image (currently unused)


#### `line`
Draws a line from (x1,y1) to (x2,y2)
* _float $x1_: starting x position from the top left of the document in PT
* _float $y1_: starting y position from the top left of the document in PT
* _float $x2_: ending x position from the top left of the document in PT
* _float $y2_: ending y position from the top left of the document in PT
* _array $color_: color array in the format `[r, g, b, "alpha" => alpha]` where r, g, b, and alpha are decimal values between 0 and 1
* _float $width_: width of the line in PT
* _array $style_: an array which sets the dash pattern, is a series of length values in PT, which are the lengths of the on and off dashes

#### `text`
Adds text to the current page
* _float $x_: x position from the top left of the document in PT
* _float $y_: y position from the top left of the document in PT
* _string $text_: the text to write
* _string $font_: the font file to use
* _float $size_: the font size, in points
* _array $color_: color array in the format `[r, g, b, "alpha" => alpha]` where r, g, b, and alpha are decimal values between 0 and 1
* _float $word_space_: word spacing adjustment
* _float $char_space_: character spacing adjustment
* _float $angle_: angle to write the text at, measured clockwise starting from the x-axis

#### `page_text`
Adds text to every page of the document. The "{PAGE_NUM}" and "{PAGE_COUNT}" text variables are replaced with the current page number and total number of pages, respectively.
* _float $x_: x position from the top left of the document in PT
* _float $y_: y position from the top left of the document in PT
* _string $text_: the text to write
* _string $font_: the font file to use
* _float $size_: the font size, in points
* _array $color_: color array in the format `[r, g, b, "alpha" => alpha]` where r, g, b, and alpha are decimal values between 0 and 1
* _float $word_space_: word spacing adjustment
* _float $char_space_: char spacing adjustment
* _float $angle_: angle to write the text at, measured clockwise starting from the x-axis

**Note**: For versions of dompdf before 2.0.0, `page_text` is actually processed during output generation, so it will always affect all pages independent of the point where it is called.

#### `page_script`
Processes a callback for every page of the document. Currently only available in the Cpdf and PDFLib adapters.
* _callable $callback_: the callback function to process on every page

     The callback function receives the following four parameters:

     Parameter    | Description
     ---------    | -----
     $pageNumber  | The current page number
     $pageCount   | The total (current) number of pages
     $canvas      | The current instance of Canvas
     $fontMetrics | The instance of Dompdf\FontMetrics in use by dompdf

     Passing a callback function is supported since dompdf 1.2.0. For older versions, a script can be passed as string instead. The script is evaluated for every page of the document. The following variables are made available to the page script:

     Variable     | Description
     --------     | -----
     $PAGE_NUM    | The current page number
     $PAGE_COUNT  | The total (current) number of pages
     $pdf         | The current instance of Canvas
     $fontMetrics | The instance of Dompdf\FontMetrics in use by dompdf

     **Note**: For versions of dompdf before 2.0.0, `page_script` is actually processed during output generation, so it will always affect all pages independent of the point where it is called.

#### `get_{{backend}}`
Each implementation of Canvas provides it's own method 
for accessing the backend library. This allows you to call methods
of the backend that are not represented in the Canvas API.
* `get_cpdf` (Cpdf)
* `get_pdflib` (PDFLib)
* `get_image` (GD)

The following snippet uses the Canvas API to render a footer on every page 
of a document:

```php
$dompdf = new Dompdf();
$dompdf->loadHtml(<<<'EOL'
    <style>
    .container {
        page-break-before: always;
    }
    .container:first-of-type {
        page-break-before: auto;
    }
    </style>
    <div class="container"><h1>Chapter One</h1></div> 
    <div class="container"><h1>Chapter Two</h1></div> 
    <div class="container"><h1>Chapter Three</h1></div> 
EOL
);
$dompdf->render();
$canvas = $dompdf->getCanvas();
$canvas->page_script(function ($pageNumber, $pageCount, $canvas, $fontMetrics) {
    $text = "Page $pageNumber of $pageCount";
    $font = $fontMetrics->getFont('monospace');
    $pageWidth = $canvas->get_width();
    $pageHeight = $canvas->get_height();
    $size = 12;
    $width = $fontMetrics->getTextWidth($text, $font, $size);
    $canvas->text($pageWidth - $width - 20, $pageHeight - 20, $text, $font, $size);
});
$dompdf->stream();
```

### Callbacks

Callbacks are functions that are executed by Dompdf at certain points 
during the rendering process. 

To configure a callback you set up an array of arrays, where each inner
array specifies the callback event and the function to execute.

```php
$callbacks = [
  [
    "event" => "begin_frame",
    "f" => function ($frame, $canvas, $fontMetrics) { ... }
  ]
];
```

The callback events are:
* `begin_page_reflow`: called before page reflow
* `begin_frame`: called before a frame is rendered
* `end_frame`: called after frame rendering is complete
* `begin_page_render`: called before a page is rendered
* `end_page_render`: called after page rendering is complete
* `end_document`: called for every page after rendering is complete (since 2.0.0)

Callbacks receive three arguments for all events but `end_document`:

Parameter    | Description
---------    | -----
$frame       | The current frame
$canvas      | The current instance of Canvas
$fontMetrics | The instance of Dompdf\FontMetrics in use by dompdf

For `end_document`, they receive four arguments instead:

Parameter    | Description
---------    | -----
$pageNumber  | The current page number
$pageCount   | The total number of pages
$canvas      | The current instance of Canvas
$fontMetrics | The instance of Dompdf\FontMetrics in use by dompdf

**Note:** For versions of dompdf before 2.0.0, callbacks receive a single argument instead, which is an array containing the current frame and the Canvas instance. The array is structured as follows:

```php
[
  0 => Canvas, "canvas" => Canvas,
  1 => Frame,  "frame"  => Frame,
];
```

The following sample uses a callback to render a footer that 
reflects the current H1 for a section:

```php
$dompdf = new Dompdf();
$dompdf->loadHtml(<<<'EOL'
    <style>
    .container {
        page-break-before: always;
    }
    .container:first-of-type {
        page-break-before: auto;
    }
    </style>
    <div class="container"><h1>Chapter One</h1></div> 
    <div class="container"><h1>Chapter Two</h1></div> 
    <div class="container"><h1>Chapter Three</h1></div> 
EOL
);
$fontMetrics = $dompdf->getFontMetrics();
$GLOBALS['SECTION'] = null;
$dompdf->setCallbacks(
    [
        [
            'event' => 'begin_frame',
            'f' => function ($frame) {
                $node = $frame->get_node();
                if ($node->nodeName === 'h1') {
                    $GLOBALS['SECTION'] = $node->textContent;
                }
            }
        ],
        [
            'event' => 'end_page_render',
            'f' => function ($frame, $canvas) use ($fontMetrics) {
                $text = $GLOBALS['SECTION'];
                $font = $fontMetrics->getFont('monospace');
                $pageWidth = $canvas->get_width();
                $pageHeight = $canvas->get_height();
                $size = 12;
                $width = $fontMetrics->getTextWidth($text, $font, $size);
                $canvas->text($pageWidth - $width - 20, $pageHeight - 20, $text, $font, $size);
            }
        ]
    ]
);
$dompdf->render();
$dompdf->stream();
```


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

The following variables are defined for use during PHP execution.

Variable     | Description
--------     | -----
$pdf         | The current instance of Canvas
$PAGE_NUM    | The current page number
$PAGE_COUNT  | The total number of pages as of script execution
$fontMetrics | The instance of Dompdf\FontMetrics in use by dompdf

And the following template variables are parsed when using the 
`Dompdf\Canvas::page_text()` method. To use, surround by {curly braces}.

Variable    | Description
--------    | -----
PAGE_NUM    | The current page number
PAGE_COUNT  | The total number of pages in the document


Sample embedded script:

```html
<html>
  <body>
    <script type="text/php">
      if ( isset($pdf) ) {
        $w = $pdf->get_width();
        $h = $pdf->get_height();

        $size = 6;
        $color = [0, 0, 0];
        $font = $fontMetrics->getFont("helvetica");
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
      }
    </script>
        
    <p>some text</p>
    <p style="page-break-before: always;">some text on a new page</p>

    <script type="text/php">
      if ( isset($pdf) ) {
        $h = $pdf->get_height();

        $size = 6;
        $font_bold = $fontMetrics->getFont("helvetica", "bold");
        $text_height = $fontMetrics->getFontHeight($font_bold, $size);
        $y = $h - $text_height - 24;

        // generated text written to every page after rendering
        $pdf->page_text(550, $y, "Page {PAGE_NUM} of {PAGE_COUNT}", $font_bold, $size, [0, 0, 0]);
      }
    </script>
  </body>
</html>
```

Note that the script is at the top of the HTML document. Because 
Dompdf renders content as it is encountered the script-generated 
content should be located at the start of where it should appear in 
the document. The exception are the `page_text` and `page_script` methods.
They affect all pages that have been rendered so far, so they would usually
be called at the end of the document in order to affect all pages*.

\* For versions of dompdf before 2.0.0, these methods are parsed on every page
of the document _after_ the HTML has been fully rendered, so they will affect
all pages independent of when they are called in the embedded script.


## Resource References and URI Validation

How should resources like images be referenced? Think of Dompdf as a web browser.
If you load a page into a web browser the same way you load it into Dompdf would 
the browser be able to view it?

For example, if the source path starts with `content/img/example.jpg` it is 
relative to the file location. File location depends on how you've loaded the 
document. If you load it via the web then it's relative to the URL of the page. 
If you load it via file, then it's relative to the location of the file on the 
filesystem. If you generate the HTML and feed it to Dompdf then the path is 
relative to the executing script on the file system.

### Validation Rules
Dompdf determines whether or not a resource can be loaded using validation rules.
Validation rules are defined based on the resource URI protocol (such as http://).
Dompdf parses a resource URI to determine the protocol. If the protocol matches 
a key in the `allowedProtocols` Option the URI is then run through the defined 
validation rules. Dompdf will attempt to load a resource only when the URI 
passes validation (or if there are no validation rules defined).

Users can specify their own validation rules. Rules should accept a URI and return 
an array in the following format:

```
[
  (boolean), // did the URI pass validation
  (string) // validation response message
]
```

Dompdf includes the following default validation rules.

#### data:[//]
Dompdf does not validate the content of a Data-URI, but the Data-URI protocol must be allowed.

#### file://
Dompdf will not load files that are not located under the path(s) specified by the 
`chroot` option.

For example, let's say Dompdf is located under the file path /var/libs/dompdf and 
we are executing the following PHP script under /var/www/myproject/public.

```php
$dompdf = new Dompdf();
$html = <<<HTML
<!DOCTYPE html>
<html>
    <body>
        <img src="/var/www/myproject/public/img/logo.png">
    </body>
</html>
HTML;
$dompdf->loadHtml($html);
```

In the example above the image will fail to load because the image path is outside
the `chroot` path. The `chroot` option must be updated to allow loading by Dompdf:

```php
$dompdf->getOptions()->setChroot(['/var/www/myproject/public']);
```

#### http(s)://
Remote resource will be rejected unless the `isRemoteEnabled` Option is set to true.

#### phar://
The PHAR protocol is not enabled by default. If enabled using the default validation 
rule the path to the PHAR file is validated using the same logic as file URIs.

#### Sample validation

The following samples show some ways you can use resource validation rules to help
protect your systems. These are samples only and are not necessarily recommended for
production usage. Your own implementation would need to vary based on the specific
requirements of your environment.

Prevent resource accessing on internal servers (IP 192.168.1.0/24):

```
$restrictInternal = function ($url) {
    $parsed_url = \Dompdf\Helpers::explode_url($url);
    $ip = gethostbyname($parsed_url['host']);
    $subnet = '192.168.1.0';
    $netmask = '24';
    $ip_decimal = ip2long($ip);
    $subnet_decimal = ip2long($subnet);
    $wildcard = pow(2, (32 - $netmask)) - 1;
    $netmask_decimal = ~$wildcard;

    if (($ip_decimal & $netmask_decimal) === ($subnet_decimal & $netmask_decimal)) {
        return [false, 'This host is not allowed.'];
    }
    
    // fall back to allowed
    return [true, null];
}

$options = new Dompdf\Options();
$protocols = $options->getAllowedProtocols();
$rules = $protocols['https://']['rules'];
$rules[] = $restrictInternal;
$options->addAllowedProtocol('https://', $rules);
$dompdf = new Dompdf\Dompdf($options);
```
