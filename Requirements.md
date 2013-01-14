 - PHP5+ (required)
 - [DOM extension](http://us3.php.net/manual/en/book.dom.php) (required, enabled by default)
 - [GD extension](http://php.net/manual/en/book.image.php)
 - [MBString extension](http://us3.php.net/manual/en/book.mbstring.php)
 - [allow_url_fopen](http://php.net/manual/en/filesystem.configuration.php#ini.allow-url-fopen) set to true if you need to access "remote" files (that would be file references using a URL with domain, e.g. http://example.com/image.png); this is sometimes disabled by hosting providers
 - read/write access to the directories specified by DOMPDF_TEMP_DIR, DOMPDF_FONT_DIR, and DOMPDF_FONT_CACHE by the process running dompdf (typically your web server)

dompdf includes a setup script that can report on any potential problems. It's located in dompdf/www/setup.php. Access the file via your web server.