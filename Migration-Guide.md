# Migration Guide

## 2.0.x → 3.0.0

### Rendering changes

- Borders are no longer rendered on row groups (THEAD, TBODY, TFOOT) directly. Per spec, they are ignored in the separated model and implicitly handled during table-cell rendering in the collapsed model.
- Outlines are now rendered for table rows.
- When an image can't be rendered (unsupported image type, bad image URL, etc.) and alt text is present the alt text is rendered. Otherwise, the broken image icon is rendered without. A generic "Image not found" message is no longer rendered.
- The width of the image alt text container is now fit to the width of the text.
- BMP image format support is expanded now render correctly.
- Dimensions of inline frames are now calculated based on children frame border box instead of padding box.
- Indent is now honored when the first word on the first line spans the width of the line.
- HTML input element rendering is generalized to support additional `type`s.
- Placement of absolutely positioned element within inline element is improved when using left/top coordinates.

## 1.2.2 or earlier → 2.0.0

### Callback signature change

Dompdf callbacks are now called with three individual arguments `Frame`, `Canvas`, `FontMetrics` instead of a single info array. An event set up like

```php
[
    'event' => 'begin_frame',
    'f' => function ($info) {
        $frame = $info['frame'];
        $canvas = $info['canvas'];
        ...
    }
]
```

before would now bet set up like this:

```php
[
    'event' => 'begin_frame',
    'f' => function ($frame, $canvas) {
        ...
    }
]
```

For details, see the documentation on [callbacks](https://github.com/dompdf/dompdf/wiki/Usage#callbacks).

### `page_script` is executed immediately

The `Canvas` methods `page_script`, `page_text`, and `page_line` are now executed immediately rather than during output generation. They should be called after rendering the document, or, if used in embedded PHP code, at the end of the document. Calling them before or during rendering will only have an effect on the pages rendered so far. To set up a page script before rendering, the new `end_document` [callback event](https://github.com/dompdf/dompdf/wiki/Usage#callbacks) is available, which will call `page_script` internally after rendering is complete.

## 0.8.5 or earlier → 0.8.6

### Breaking change to local resource (image, stylesheet) references

With the 0.8.6 release Dompdf security was increased so that resources 
(images, fonts, external stylesheets) that would previously load with 
the default settings may no longer load. To ensure your system continues 
to load external resources please review the following options:

* [isRemoteEnabled](https://github.com/dompdf/dompdf/blob/v0.8.6/src/Options.php#L162..L181): 
  If you load resources from other servers over the Internet this must be set to true.
* [chroot](https://github.com/dompdf/dompdf/blob/v0.8.6/src/Options.php#L46..L61): 
  If you load resources from your local filesystem make sure the files 
are within the directory specified by this option. By default chroot is set 
to the Dompdf directory.

Information on how to change these settings can be found in the readme section on [setting options](https://github.com/dompdf/dompdf/tree/v0.8.6#setting-options).

## 0.6.2 or earlier → 0.7.0

### dompdf_config.inc.php

The dompdf_config.inc.php file was removed from the library starting with
dompdf 0.7.0. All dompdf options are now set at run time. To simplify
your in-code instantiation you can implement an intermediary script to
set up dompdf and configure the options, using this intermediate script
in your project.

### Font Loading

The code refactoring required a change to the dompdf_font_family_cache.php
file. Though we have attempted to accommodate this change so that you can
perform an in-place upgrade your best option would be to install a fresh
copy of dompdf. This would, of course, require loading into the new dompdf
installation any fonts from your previous installation. You can attempt an
in-plac upgrade, but if you run into any bugs your first step should be to
reset your font directory (i.e. remove custom font files, font metrics
files, and dompdf_font_family_cache.php file).

The command-line font loader script load_font.php is no longer provide as 
part of the library. The script has been moved to the 
[dompdf-utils](https://github.com/dompdf/utils) project. In lieu of using 
an external script to load fonts you may use the `@font-face` CSS rule.
Fonts referenced in an `@font-face` rule will be installed when your 
document is rendered.

### FontMetrics is now instantiated

The FontMetrics class is now instantiated instead of static. This means
that how you access this object had to be modified. Any embedded scripts
that utilized the `FontMetrics` class in version of dompdf prior to 0.7.0
should now use the `$fontMetrics` variable. Please update your embedded
scripts.

For example, `FontMetrics::get_font('helvetica')` would now be
`$fontMetrics->getFont('helvetica')`.
