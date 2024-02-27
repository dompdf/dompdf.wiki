## Requirements

 - PHP 7.1+ (required)
 - [DOM extension](http://us3.php.net/manual/en/book.dom.php)
   (required, enabled by default)
 - [MBString extension](http://us3.php.net/manual/en/book.mbstring.php).
   MBString is required for Unicode support.
 - read/write access to the directories specified by
   `\Dompdf\Options::$tempDir`, `\Dompdf\Options::$fontDir`, and
   `\Dompdf\Options::$fontCache` by the process running dompdf
   (typically your web server)
   
Note that some of the required dependencies may have further dependencies 
(notably php-svg-lib requires sabberworm/php-css-parser).

### Optional Dependencies

The following dependencies can add support for additional functionality or 
enhance existing functionality.

 - [GD extension](http://php.net/manual/en/book.image.php): required for 
   rendering image types other than JPEG. JPEG images can be placed into the 
   rendered PDF as-is. Other image types require additional processing to 
   support transparency and other features.
   - GD is also required when background images are used since those go through
     additional processing to size the image.
   - Additionally either the [IMagick](http://php.net/manual/en/book.imagick.php) 
     or [GMagick](http://php.net/manual/en/book.gmagick.php) PHP extension 
     can be installed to improve image processing performance for certain images.
     These extensions do not replace GD but are used to compliment specific 
     functionality.
 - [OPcache](http://php.net/manual/en/book.opcache.php) 
   (OPcache, XCache, APC, etc.): improves the overall performance of PHP 
   code execution.

### Optional Configuration
 - [allow_url_fopen](http://php.net/manual/en/filesystem.configuration.php#ini.allow-url-fopen)
   set to true if you need to access "remote" files (that would be file
   references using a URL with protocol and domain,
   e.g. http://example.com/image.png); this is sometimes disabled by
   hosting providers.

### External libraries used by dompdf

 - PDF Rendering
   - CPDF (included with dompdf)
   - [PDFLib](https://www.pdflib.com) (optional alternative to CPDF, requires license)
   - GD (optional alternative to CPDF)
 - Font handling, if using fonts other than the core PDF fonts
   (courier, helvetica, times)
   - [php-font-lib](https://github.com/PhenX/php-font-lib) 0.5.x
 - Document parsing
   - [html5lib](https://github.com/Masterminds/html5-php)
 - SVG rendering
   - [php-svg-lib](https://github.com/PhenX/php-svg-lib) 0.3.x for SVG
   support

*Note: These libraries are included in the packaged release download.*