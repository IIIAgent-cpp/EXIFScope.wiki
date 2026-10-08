<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EXIFScope</h1>
<p>EXIFScope scans a webpage for images and reads their EXIF metadata (camera, exposure, date, GPS) directly in the browser. It comes in two forms:</p>
<ul>
<li><strong>Console script</strong> (<code>EXIFScope.js</code>): paste it into DevTools, nothing to install.</li>
<li><strong>npm package</strong> (<code>exifsp</code>): <code>analyzeExif()</code> for scanning a page, <code>parseImageExif()</code> for parsing an <code>ArrayBuffer</code> anywhere, including Node.</li>
</ul>
<h2>Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#api-reference">API Reference</a></li>
<li><a href="https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#result-fields">Result Fields</a></li>
<li><a href="https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#how-it-works">How It Works</a></li>
<li><a href="https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#limitations-and-faq">Limitations and FAQ</a></li>
<li><a href="https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#contributing">Contributing</a></li>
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
</html># EXIFScope

EXIFScope scans a webpage for images and reads their EXIF metadata (camera, exposure, date, GPS) directly in the browser. It comes in two forms:

- **Console script** (`EXIFScope.js`): paste it into DevTools, nothing to install.
- **npm package** (`exifsp`): `analyzeExif()` for scanning a page, `parseImageExif()` for parsing an `ArrayBuffer` anywhere, including Node.

## Pages

- [[Getting Started](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#getting-started)](#getting-started)
- [[API Reference](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#api-reference)](#api-reference)
- [[Result Fields](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#result-fields)](#result-fields)
- [[How It Works](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#how-it-works)](#how-it-works)
- [[Limitations and FAQ](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#limitations-and-faq)](#limitations-and-faq)
- [[Contributing](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#contributing)](#contributing)

## At a glance

| | |
|---|---|
| Formats | JPEG, PNG, WebP |
| Tags read | Make, model, date, date taken, exposure, aperture, ISO, focal length, GPS |
| Runs in | Any browser (scan), any JS runtime (parse only) |
| License | BSD 3-Clause |


---

# Getting Started

## Option 1: Console (no install)

1. Open the page you want to scan.
2. Open DevTools and go to the Console tab.
3. Paste the contents of `EXIFScope.js` and press Enter. Some browsers make you type `allow pasting` first.

The results print as a table and are stored in `window.__deepExifResults`.

Read the script before pasting it. Only run console code you have read and trust.

## Option 2: npm package

```bash
npm install exifsp
```

The package is ESM only (`"type": "module"`), so use `import`, not `require`.

```js
import { analyzeExif, parseImageExif } from "exifsp";

// Browser only: scan the current page
const results = await analyzeExif({ logToConsole: true });

// Anywhere: parse bytes you already have
const buffer = await file.arrayBuffer();
const exif = parseImageExif(buffer);
```

## Which one should I use?

| I want to... | Use |
|---|---|
| Quickly check a page I'm looking at | Console script |
| Build page scanning into my own tool | `analyzeExif()` |
| Read EXIF from a file or upload | `parseImageExif()` |
| Read EXIF in Node | `parseImageExif()` |


---

# API Reference

## `analyzeExif(options?)`

```ts
function analyzeExif(options?: AnalyzeOptions): Promise<ImageResult[]>
```

Finds every image source in the page, fetches each one, parses its EXIF data and returns one `ImageResult` per source. Browser only: it needs `window` and `document`.

### `AnalyzeOptions`

| Option | Type | Default | Description |
|---|---|---|---|
| `rangeBytes` | `number` | `131072` | Bytes requested per image when the server supports `Range` requests |
| `rootElement` | `Document \| Element \| ShadowRoot` | `document` | Where to start scanning |
| `logToConsole` | `boolean` | `false` | Print the results with `console.table` |

### Example

```js
const results = await analyzeExif({
  rootElement: document.querySelector("main"),
  rangeBytes: 256 * 1024,
});

const withGps = results.filter(r => r.gpsCoordinates !== "N/A");
console.log(withGps);
```

## `parseImageExif(arrayBuffer)`

```ts
function parseImageExif(arrayBuffer: ArrayBuffer): RawExifData | null
```

Parses an image already in memory. Returns `null` when the format is unsupported or no EXIF data is found. It has no DOM dependency, so it works in Node and workers.

### Example

```js
import { readFile } from "node:fs/promises";
import { parseImageExif } from "exifsp";

const bytes = await readFile("photo.jpg");
const exif = parseImageExif(
  bytes.buffer.slice(bytes.byteOffset, bytes.byteOffset + bytes.byteLength)
);
console.log(exif?.make, exif?.model, exif?.gps);
```

## Types

```ts
interface RawExifData {
  make?: string | null;
  model?: string | null;
  date?: string | null;
  dateOriginal?: string | null;
  exposureTime?: number | null;
  fNumber?: number | null;
  iso?: number | null;
  focalLength?: number | null;
  gps?: { latitude: number; longitude: number };
}
```

See [[Result Fields](https://claude.ai/chat/4025d37e-a46c-48b9-a5ec-ecc0fc69c536#result-fields)](#result-fields) for `ImageResult`.


---

# Result Fields

Each entry returned by `analyzeExif()` is an `ImageResult`.

| Field | Description |
|---|---|
| `index` | Position in the results |
| `type` | Where the source came from (e.g. `img`, `img srcset`, CSS background) |
| `location` | Where in the DOM it was found |
| `url` | The image URL that was fetched |
| `dimensions` | Rendered or natural size when available |
| `altText` | The element's `alt` text when it has one |
| `cameraMake` | Camera manufacturer |
| `cameraModel` | Camera model |
| `dateTaken` | Original capture date |
| `exposure` | Formatted exposure time, e.g. `1/250s` |
| `aperture` | Formatted f-number, e.g. `f/1.8` |
| `iso` | ISO value |
| `gpsCoordinates` | Latitude and longitude as text, or `N/A` |
| `status` | What happened with this image (see below) |
| `rawExif` | The parsed `RawExifData`, including focal length, or `null` |

## Status values

`status` tells you why a row may be empty. Typical values include a successful read, `No Metadata Found` (the image has no EXIF block, or the format is unsupported), `CORS Blocked`, and `Network Error`. The exact strings can change between versions, so match loosely or check for `rawExif` instead.

## EXIF tags read

| Tag | ID |
|---|---|
| Make | `0x010F` |
| Model | `0x0110` |
| Date | `0x0132` |
| Exif IFD pointer | `0x8769` |
| DateTimeOriginal | `0x9003` |
| ExposureTime | `0x829A` |
| FNumber | `0x829D` |
| ISO | `0x8827` |
| FocalLength | `0x920A` |
| GPS IFD pointer | `0x8825` |
| GPS latitude/longitude and their refs | GPS IFD tags 1 to 4 |


---

# How It Works

## 1. Collect image sources

The scanner walks the DOM from `rootElement` and records every image source it finds:

- `<img>` and its `srcset`
- `<source srcset>`
- CSS `background-image`, `list-style-image` and `border-image-source`, on the element and on `::before` and `::after`
- Open shadow roots, tracked with a visited set so nothing is scanned twice
- In the npm package, `<video poster>` and SVG `<image>` as well

## 2. Fetch efficiently

For each URL the scanner asks for only the first `rangeBytes` bytes with a `Range` header, since EXIF data sits at the start of the file. If the server ignores `Range` and returns the whole file, or the metadata lies beyond the first chunk, it falls back to a full download. Results are cached by URL.

## 3. Detect the format

| Format | How it's found |
|---|---|
| JPEG | Walk the marker segments to the `APP1` segment that holds `Exif` |
| PNG | Walk the chunks to the `eXIf` chunk |
| WebP | `RIFF` container, walking chunks (with odd-size padding) to the `EXIF` chunk |

Anything else returns no metadata.

## 4. Parse the TIFF structure

The EXIF block is a TIFF structure:

1. Read the byte-order marker (`II` little-endian or `MM` big-endian).
2. Follow the offset to **IFD0** and read its entries.
3. Follow the Exif pointer to the **Exif IFD** for exposure, aperture, ISO and focal length.
4. Follow the GPS pointer to the **GPS IFD** for coordinates.

Every read is bounds-checked, so a truncated or corrupt file returns partial or no data instead of throwing.

## 5. Format the output

Raw values are turned into display text: exposure as a fraction, aperture as `f/N`, GPS as signed decimal degrees using the N/S and E/W reference tags.


---

# Limitations and FAQ

## Limitations

- HEIC, AVIF and TIFF files are not supported.
- Cross-origin images must send CORS headers or they cannot be read.
- Strict page CSP (`connect-src`) can block fetches even from the console.
- Closed shadow roots, iframes and `data:` URIs are not scanned.
- Images are fetched one at a time, so very large pages take a while.
- Only about ten tags are read. This is not a full forensic EXIF reader.

## FAQ

**Why does an image show `No Metadata Found`?**
Most websites strip EXIF on upload or through their image CDN. The image may also be in an unsupported format.

**Why `CORS Blocked`?**
The image comes from another origin that doesn't allow reading. The browser blocks the response and the scanner cannot get around it.

**Does it upload anything?**
No. Everything runs in your browser. It does request image URLs from whichever servers host them.

**Can I use it to find photos that leak location?**
Yes. Filter the results for rows where `gpsCoordinates` isn't `N/A`.

**How is this different from `exifr` or `exif-js`?**
Those libraries parse one file well and support more formats. EXIFScope's focus is scanning a whole page, including shadow DOM and CSS images, and it needs no install in console form. For parsing a single file, they are the better choice.

**Does it work in Node?**
`parseImageExif()` does. `analyzeExif()` needs a browser.


---

# Contributing

## Setup

```bash
git clone https://github.com/IIIAgent-cpp/EXIFScope.git
cd EXIFScope
npm install
npm run build
```

The TypeScript source is `EXIFSP.ts`. `npm run build` compiles it to `dist/`.

## Reporting bugs

Open an issue with:

- The page or image that caused it, if you can share it
- The browser and version
- What you expected and what you got

For images that crash or confuse the parser, attach a small sample file with any private data removed.

## Pull requests

- Keep changes focused.
- Say whether a change affects the console script, the npm package, or both.
- Don't commit `node_modules` or `dist` artifacts unless asked.

## License

By contributing you agree your contribution is licensed under BSD 3-Clause.
