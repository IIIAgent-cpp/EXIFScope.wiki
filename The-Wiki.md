<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EXIFScope</h1>
<p>EXIFScope scans a webpage for images and reads their EXIF metadata (camera, exposure, date, GPS) directly in the browser. It comes in two forms:</p>
<ul>
<li><strong>Console script</strong> (<code>EXIFScope.js</code>): paste it into DevTools, nothing to install.</li>
<li><strong>npm package</strong> (<code>exifsp</code>): <code>analyzeExif()</code> for scanning a page, <code>parseImageExif()</code> for parsing an <code>ArrayBuffer</code> anywhere, including Node.</li>
</ul>
<h2>At a glance</h2>

  |  
-- | --
Formats | JPEG, PNG, WebP
Tags read | Make, model, date, date taken, exposure, aperture, ISO, focal length, GPS
Runs in | Any browser (scan), any JS runtime (parse only)
License | BSD 3-Clause


<p>Anything else returns no metadata.</p>
<h2>4. Parse the TIFF structure</h2>
<p>The EXIF block is a TIFF structure:</p>
<ol>
<li>Read the byte-order marker (<code>II</code> little-endian or <code>MM</code> big-endian).</li>
<li>Follow the offset to <strong>IFD0</strong> and read its entries.</li>
<li>Follow the Exif pointer to the <strong>Exif IFD</strong> for exposure, aperture, ISO and focal length.</li>
<li>Follow the GPS pointer to the <strong>GPS IFD</strong> for coordinates.</li>
</ol>
<p>Every read is bounds-checked, so a truncated or corrupt file returns partial or no data instead of throwing.</p>
<h2>5. Format the output</h2>
<p>Raw values are turned into display text: exposure as a fraction, aperture as <code>f/N</code>, GPS as signed decimal degrees using the N/S and E/W reference tags.</p>
<hr>
<h1>Limitations and FAQ</h1>
<h2>Limitations</h2>
<ul>
<li>HEIC, AVIF and TIFF files are not supported.</li>
<li>Cross-origin images must send CORS headers or they cannot be read.</li>
<li>Strict page CSP (<code>connect-src</code>) can block fetches even from the console.</li>
<li>Closed shadow roots, iframes and <code>data:</code> URIs are not scanned.</li>
<li>Images are fetched one at a time, so very large pages take a while.</li>
<li>Only about ten tags are read. This is not a full forensic EXIF reader.</li>
</ul>
<h2>FAQ</h2>
<p><strong>Why does an image show <code>No Metadata Found</code>?</strong>
Most websites strip EXIF on upload or through their image CDN. The image may also be in an unsupported format.</p>
<p><strong>Why <code>CORS Blocked</code>?</strong>
The image comes from another origin that doesn't allow reading. The browser blocks the response and the scanner cannot get around it.</p>
<p><strong>Does it upload anything?</strong>
No. Everything runs in your browser. It does request image URLs from whichever servers host them.</p>
<p><strong>Can I use it to find photos that leak location?</strong>
Yes. Filter the results for rows where <code>gpsCoordinates</code> isn't <code>N/A</code>.</p>
<p><strong>How is this different from <code>exifr</code> or <code>exif-js</code>?</strong>
Those libraries parse one file well and support more formats. EXIFScope's focus is scanning a whole page, including shadow DOM and CSS images, and it needs no install in console form. For parsing a single file, they are the better choice.</p>
<p><strong>Does it work in Node?</strong>
<code>parseImageExif()</code> does. <code>analyzeExif()</code> needs a browser.</p>
<hr>
<h1>Contributing</h1>
<h2>Setup</h2>
<pre><code class="language-bash">git clone https://github.com/IIIAgent-cpp/EXIFScope.git
cd EXIFScope
npm install
npm run build
</code></pre>
<p>The TypeScript source is <code>EXIFSP.ts</code>. <code>npm run build</code> compiles it to <code>dist/</code>.</p>
<h2>Reporting bugs</h2>
<p>Open an issue with:</p>
<ul>
<li>The page or image that caused it, if you can share it</li>
<li>The browser and version</li>
<li>What you expected and what you got</li>
</ul>
<p>For images that crash or confuse the parser, attach a small sample file with any private data removed.</p>
<h2>Pull requests</h2>
<ul>
<li>Keep changes focused.</li>
<li>Say whether a change affects the console script, the npm package, or both.</li>
<li>Don't commit <code>node_modules</code> or <code>dist</code> artifacts unless asked.</li>
</ul>
<h2>License</h2>
<p>By contributing you agree your contribution is licensed under BSD 3-Clause.</p></body></html><!--EndFragment-->
</body>
</html>