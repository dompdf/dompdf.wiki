<h1><a name="Introduction"></a>Introduction<a href="#Introduction" class="section_anchor"></a></h1>

<p>dompdf includes an experimental HTML5 parser: <a href="https://github.com/html5lib/html5lib-php" rel="nofollow">html5lib</a>. It can be activated by setting <code>DOMPDF_ENABLE_HTML5PARSER</code> to <code>true</code>.</p>

<h1><a name="What_is_an_HTML5_parser?"></a>What is an HTML5 parser?</h1>

<p>An HTML parser is a library or software able to read an HTML source code and translate it into a <a href="http://www.w3.org/TR/DOM-Level-2-Core/introduction.html" rel="nofollow">DOM tree</a>.</p>

<p>The difference between a regular HTML parser and an HTML5 parser is that the latter knows how to deal with badly structured HTML code as all the cases are strictly defined in <a href="http://www.w3.org/TR/html5/parsing.html" rel="nofollow">W3C specifications</a>.</p>

<h1><a name="What_does_it_mean_for_dompdf?"></a>What does it mean for dompdf?</h1>

<p>Having an HTML5 parser, dompdf will be able to handle more poorly written HTML documents.</p>

<p>For example, it happens that a <code>table</code> element has rows without closing <code>tr</code> elements.  A regular HTML parser (the one embedded with the PHP DOM extension: libxml) won't be able to handle it well and may, for example, ignore this line or append the next cells to the current line. An HTML5 parser will handle it like if the <code>&lt;/tr&gt;</code> tag is present. </p>
 