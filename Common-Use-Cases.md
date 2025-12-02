# Samples for Common Use Cases

To ensure maximum compatibility you should follow all of the following
steps. Click through for additional details.

 - [Header and Footer](#header-and-footer)
 - [Generated Content](#generated-content) (e.g. page numbers)
 - [Custom HTTP Stream Context](#custom-http-stream-context)
 - [Using CSS Frameworks like Bootstrap or Tailwind](#using-css-frameworks-like-bootstrap-or-tailwind)

## Header and Footer

Elements style with `position: fixed` are rendered similar to absolutely positioned content, with the addition that they are rendered on every page.

```
<html>
  <head>
    <style>
      #header {
        position: fixed;
        left: 0px; top: 0px; right: 0px; height: 100px;
        background-color: orange;
      }
    </style>
  </head>
  <body>
    <div id="header"></div>
  </body>
</html>
```

Take note that the placement of absolute or fixed positioned elements is based on the document content box (i.e. the page minus the margins). If you position an element at [0, 0, 0] as in the above example the header may cover content. To avoid this the header or footer should be shifted into the page margins.

```
<html>
  <head>
    <style>
      @page {
        margin: 100px 50px;
      }
      #header {
        position: fixed;
        left: -50px; top: -100px; right: -50px; height: 100px;
        background-color: orange;
      }
    </style>
  </head>
  <body>
    <div id="header"></div>
    <p>some content</p>
  </body>
</html>
```

### Exclusion from a specific page

There may be occasion to exclude headers and footers from certain pages of a document. For example, the first page may be a cover sheet that should not include headers or footers. The most reliable method of excluding an element from a page is to use callbacks to modify the element styling as it is being rendered.

The following sample callback shows how you might achieve this, though the specific logic you would use in your own code may vary.

```
$dompdf->setCallbacks([
    [
        'event' => 'begin_frame',
        'f' => function ($frame, $canvas, $fontMetrics) {
            $style = $frame->get_style();
            if ($canvas->get_page_number() === 1 && $style->position === "fixed") {
                $style->set_used("display", "none");
            }
        }
    ]
]);
```

### Notes for older versions of Dompdf

Note: In release 3.1.0 and prior Dompdf renders fixed-position content starting on either page 1 or page 2. The start page depends on whether or not the first page break was encountered before the element in the document flow. This is because of how fixed-position elements were captured and replicated across pages. Headers/footers that need to be rendered on all pages in those releases should be at the top of the HTML source.

```
<html>
  <head>
    <style>
      #header {
        position: fixed;
        left: 0px; top: 0px; right: 0px; height: 100px;
        background-color: orange;
      }
    </style>
  </head>
  <body>
    <p style="page-break-after: always;">some content</p>
    <div id="header">starts on page 2</div>
  </body>
</html>
```

## Generated Content

CSS generated content can be used in combination with CSS counters to display the current page number. A bundled "page" counter can be used to retrieve the current page number.

```
<html>
  <head>
    <style>
      .page_number:before {
        content: "Page " counter(page);
      }
    </style>
  </head>
  <body>
    <p style="page-break-after: always;"><span class="page_number"></span></p>
    <p><span class="page_number"></span></p>
  </body>
</html>
```

Dompdf does not currently support generating the total number of pages using CSS. In order to generate that content you have to utilize the Canvas API to render an object on every page after Dompdf has completed it's rendering.

See the [Dompdf API](Usage#dompdf-api) documentation for more details on using the API.

## Custom HTTP Stream Context

You can supply a custom HTTP stream context when you need to modify the defaults. This is useful for doing such things as adding a basic authentication header.

```
$auth = base64_encode("username:password");
$context = stream_context_create(array(
  'http' => array(
    'header' => "Authorization: Basic $auth"
  )
));
$dompdf->setHttpContext($context);
```

The same context is used for all HTTP requests made by Dompdf. Customizing the context only works for files retrieved using file_get_contents, which is the default when the allow_url_fopen PHP setting is true.

## Using CSS Frameworks like Bootstrap or Tailwind

**Under construction**

Since dompdf supports CSS, it's in principle compatible with CSS frameworks like Bootstrap or Tailwind. However, there are a few things to consider:

* Embedding them from a remote URL (like `<link rel="stylesheet" href="https://...">`) is never a good idea: Since dompdf runs on your server (and not in the user's browser), it would considerably slow down the PDF generation, since your server would need to fetch the remote URL each time **(?)**.  
If you still want to do it this way, you need to enable [`isRemoteEnabled`](https://github.com/dompdf/dompdf/wiki/Usage#options).

* dompdf doesn't support `box-sizing:border-box` yet (see https://github.com/dompdf/dompdf/issues/669), which is Bootstrap's default setting for arranging elements.

* Loading large CSS files (Bootstrap's `.min.css` has around 250 kB) brings two performance drawbacks:
  * dompdf needs to figure out which styles are relevant to include in the PDF. This slows down PDF generation on your server. **Is this noteworthy at all?**
  * dompdf does not include the full Bootstrap file in each PDF file. However, it does include all styles it found out as being relevant. This will considerably increase the final PDF file size.

  Bottom line: If you just need a few classes, you're certainly better off if you just copy their declarations into you own in-page `<style>`.