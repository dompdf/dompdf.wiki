#Creating PDF/A documents with Dompdf

With the 3.1.0 release Dompdf has experimental support for creating PDF documents that conform to the PDF/A-3b specification.

Note: Dompdf performs additional processing to include necessary data structures to conform to the specification, but it does not enforce conformance to the specification nor does it warn when usage will prevent PDF/A validation. As such it is possible to produce a non-conforming PDF even if PDF/A support is enabled.

## Requirements

### Use only embedded fonts

Dompdf uses core PDF fonts for certain family mappings (see [About Fonts and Character Encoding](https://github.com/dompdf/dompdf/wiki/About-Fonts-and-Character-Encoding) for details). Because these fonts are not embedded in the PDF, you must ensure your document does not reference a font family that maps to one of these fonts.

The most common scenario where Dompdf will use one of these fonts is when your document specifies a generic font family (e.g., sans-serif). You may remap these font families to use an embeddable font.

Remapping these fonts programmatically is the easiest method.

```
$dompdf = new Dompdf();
$font_metrics = $dompdf->getFontMetrics();
$font_metrics->setFontFamily("monospace", $font_metrics->getFamily("DejaVu Sans Mono"));
$font_metrics->setFontFamily("sans-serif", $font_metrics->getFamily("DejaVu Sans"));
$font_metrics->setFontFamily("serif", $font_metrics->getFamily("DejaVu Serif"));
```

Remapping can also be done via CSS. A `@font-face` definition would have to be supplied for all variants (normal, bold, italic, bold-italic) of each generic family (monospace, sans-serif, serif). Only a single variant is shown below as an example.

```
<style>
@font-face {
    font-family: "sans-serif";
    font-weight: normal;
    font-style: normal;
    src: url(...) format(truetype);
}
</style>
```

You can also craft your document to omit any reference to the generic font families, in which case an embeddable font should also be specified as Dompdf's default font.

```
$options = new Options([
    "defaultFont" => "DejaVu Sans"
]);
```

