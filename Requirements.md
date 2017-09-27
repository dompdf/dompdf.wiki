## Requirements

 - PHP 5.3+ (required)
 - [DOM extension](http://us3.php.net/manual/en/book.dom.php)
   (required, enabled by default)
 - [GD extension](http://php.net/manual/en/book.image.php)
 - [MBString extension](http://us3.php.net/manual/en/book.mbstring.php).
   MBString is required for Unicode support.
 - read/write access to the directories specified by
   `\Dompdf\Options::$tempDir`, `\Dompdf\Options::$fontDir`, and
   `\Dompdf\Options::$fontCache` by the process running dompdf
   (typically your web server)
   
### Optional Configuration
 - [allow_url_fopen](http://php.net/manual/en/filesystem.configuration.php#ini.allow-url-fopen)
   set to true if you need to access "remote" files (that would be file
   references using a URL with protocol and domain,
   e.g. http://example.com/image.png); this is sometimes disabled by
   hosting providers.

### External libraries used by dompdf

 - PDF Rendering
   - CPDF (included with dompdf)
   - PDFLib
 - Font handling  if using fonts other than the core PDF fonts
   (courier, helvetica, times)
   - [php-font-lib](https://github.com/PhenX/php-font-lib) 0.5.x
 - Document parsing
   - html5lib (included with dompdf)
 - SVG rendering
   - [php-svg-lib](https://github.com/PhenX/php-svg-lib) 0.3.x for SVG
   support

*Note: These libraries are included in the release download.*
