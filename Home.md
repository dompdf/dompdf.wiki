[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

dompdf is an HTML to PDF converter. At its heart, dompdf is (mostly) CSS2.1
compliant HTML layout and rendering engine written in PHP. It is a style-driven
renderer: it will download and read external stylesheets, inline style tags,
and the style attributes of individual HTML elements. It also supports most
presentational HTML attributes.

PDF rendering is currently provided either by a bundled version the
CPDF class or PDFLib ([www.pdflib.com](http://www.pdflib.com)).
In order to use PDFLib with dompdf the PDFLib PHP extension is required
(available from PDFLib). Using PDFLib improves performance and reduces the
memory requirements of dompdf somewhat while the CPDF class, though slightly
slower, eliminates any dependencies on external PDF libraries.

 * [Features](wiki/Features)
 * [CSS Compatibility](wiki/CSSCompatibility)
 * [Requirements](wiki/Requirements)
 * [Usage](wiki/Usage)
 * [Unicode How-to](wiki/UnicodeHowTo)
 * [Securing dompdf](wiki/Securing-dompdf)
 * [Roadmap](wiki/Roadmap)