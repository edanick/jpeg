# jpeg.qs — pure-Silver JPEG codec

A JPEG **decoder and encoder** written entirely in Silver — baseline and
progressive, JFIF — with zero native grants, no `#on` regions and no
dependency beyond the compiler-builtin `fs` namespace. It ships as a `.qs`
(QuickSilver) library for any Silver project.

[`SPEC.md`](SPEC.md) is the normative specification (requirements, traceability
IDs, test plan, resolved design decisions). This page is the quick orientation
plus the API reference.

## Features

**Decoder**

- Baseline sequential (`SOF0`), extended sequential (`SOF1`) and progressive
  (`SOF2`: DC/AC first scans, refinement scans, EOB runs, successive
  approximation validation)
- Grayscale (1 component) and YCbCr / RGB (3 components), 8-bit samples
- Restart markers (`DRI` / `RSTn`) with sequence checking
- Metadata, exposed raw: JFIF version and density, EXIF orientation / colour
  space / ISO / GPS, ICC profile (APP2 chunks stitched by sequence), COM
  comment, Adobe APP14
- Unknown segments are skipped by length; bytes after `EOI` are ignored
- Integer ISLOW IDCT, BT.601 YCbCr→RGB, nearest-neighbour chroma upsampling
- Never throws — every failure is an error code on the result object

**Encoder**

- Baseline (`SOF0`) by default; progressive (`SOF2`) opt-in
- Quality 1–100 (libjpeg scaling formula), default 90, out-of-range clamped
- Chroma subsampling 4:4:4, 4:2:2 or 4:2:0 (default)
- Writes a 1-component grayscale file automatically when every pixel has R=G=B
- Optional restart interval
- Optional comment, ICC profile, EXIF orientation and pixel density
- Optimized (per-scan) Huffman tables, so every legal image can be coded

**Both sides**

- Memory-lean: decoded planes live in packed `int[]` scratch (a `byte[]`
  costs 8 bytes per element in Silver, so the packed form stores two pixels
  per slot) and `rgba()` is built lazily
- Resource caps enforced with clean errors: 65535×65535 maximum, 256 M
  pixels, 1000 scans

## Build

Requires the Silver toolchain (`silverc`; 0.7.11 is the version the test
suite is proven against).

```
silverc jpeg.srp                      # -> build/jpeg.qs
```

To use the library in your own project, copy `build/jpeg.qs` into that
project's root — the compiler refuses imports that leave the project root —
then `import * from jpeg;`.

## Usage

### Decode

```silver
import * from jpeg;

void main() {
    JpegImage img = jpegDecode("hero.jpg");
    if (img.valid() == false) {
        printline("decode failed: " + img.errorMessage());
        exit(1);
    }
    printline(img.width() + "x" + img.height());

    // per-pixel reads go straight to the packed planes (no byte[] is built)
    printline("pixel (10,20): " + img.redAt(10, 20) + "," + img.greenAt(10, 20) + "," + img.blueAt(10, 20));

    // the full R8G8B8A8 stream, materialised lazily (alpha is always 255)
    byte[] rgba = img.rgba();

    // metadata, returned raw for the caller to interpret
    printline("comment=\"" + img.comment() + "\" orientation=" + img.orientation());
}
```

Use `jpegDecodeBytes(byte[])` for data already in memory (e.g. from `fs.read`).

### Encode

```silver
import * from jpeg;

void main() {
    int width = 64;
    int height = 64;
    byte[] rgba = new byte[width * height * 4];
    for (int y = 0; y < height; y++) {
        for (int x = 0; x < width; x++) {
            int at = (y * width + x) * 4;
            rgba[at] = 200;
            rgba[at + 1] = 30;
            rgba[at + 2] = 90;
            rgba[at + 3] = 255;
        }
    }

    // simple: quality only (baseline, 4:2:0)
    bool wrote = jpegWrite("out.jpg", width, height, rgba, 85);
    if (wrote == false) {
        printline("write failed");
    }

    // advanced: every knob
    JpegOptions options = new JpegOptions();
    options.quality = 95;
    options.subsampling = 0;       // 4:4:4
    options.progressive = true;
    options.restartInterval = 4;   // RST marker every 4 MCUs (0 = off)
    options.comment = "hello from Silver";
    byte[] jpg = jpegEncodeAdvanced(width, height, rgba, options);
    if (jpg.length == 0) {
        printline("encode failed: bad shape or subsampling");
    }
}
```

## API

### Entry points

| Function | Description |
|---|---|
| `JpegImage jpegDecode(string path)` | Decode a file. A missing or unreadable file gives an invalid image (error 10). Never throws. |
| `JpegImage jpegDecodeBytes(byte[] data)` | Decode an in-memory buffer. |
| `byte[] jpegEncode(int width, int height, byte[] rgba, int quality)` | RGBA8 in, full JPEG bytes out. Baseline, 4:2:0. |
| `bool jpegWrite(string path, int width, int height, byte[] rgba, int quality)` | `jpegEncode` followed by `fs.write`. |
| `byte[] jpegEncodeAdvanced(int width, int height, byte[] rgba, JpegOptions options)` | Full control. `options` may be `null` for the defaults. |
| `bool jpegWriteAdvanced(string path, int width, int height, byte[] rgba, JpegOptions options)` | `jpegEncodeAdvanced` followed by `fs.write`. |

Encoding returns an empty `byte[]` (and `jpegWrite`/`jpegWriteAdvanced`
return `false`) when `width` or `height` is below 1 or above the caps, when
`rgba.length != width * height * 4`, or when `subsampling` is out of range.

### `JpegImage`

| Method | Returns |
|---|---|
| `width()`, `height()` | Dimensions (0 after a failed decode) |
| `valid()` | `true` only if the decode succeeded |
| `error()` | Error code (see below), 0 = OK |
| `errorMessage()` | Human-readable error text |
| `packedRgba()` | `int[]` — the primary, memory-lean form. Byte *i* lives in bits `8*(i%8)` of slot `i/8`. |
| `rgba()` | `byte[]` RGBA8 stream, built lazily on first call |
| `redAt(x, y)`, `greenAt(x, y)`, `blueAt(x, y)` | 0–255; out-of-bounds reads return 0 |
| `alphaAt(x, y)` | Always 255 in bounds (JPEG has no alpha) |
| `pixelAt(x, y)` | `0xRRGGBBFF` |
| `isProgressive()`, `isGrayscale()` | Kind of frame |
| `orientation()` | EXIF orientation, raw (0 if absent) |
| `colorSpace()`, `exposureISO()` | EXIF values, raw |
| `gpsRaw()` | EXIF GPS payload bytes |
| `iccProfile()` | ICC profile bytes, empty if none |
| `comment()` | COM segment text, `""` if none |
| `densityX()`, `densityY()`, `densityUnits()` | JFIF density (units: 0 = none, 1 = dpi, 2 = dpcm) |
| `jfifVersion()` | e.g. `"1.02"`; `""` if there is no JFIF header |

### `JpegOptions`

| Field | Default | Meaning |
|---|---|---|
| `quality` | `90` | 1–100, clamped into range (never an error) |
| `subsampling` | `2` | `0` = 4:4:4, `1` = 4:2:2, `2` = 4:2:0 |
| `progressive` | `false` | Write a multi-scan `SOF2` file instead of `SOF0` |
| `restartInterval` | `0` | MCUs between `RSTn` markers; 0 = off (clamped to 65535) |
| `comment` | `""` | COM segment |
| `iccProfile` | empty | APP2 `ICC_PROFILE` chunks |
| `orientation` | `0` | EXIF orientation 1–8; any other value writes no EXIF segment |
| `densityX`, `densityY` | `1` | JFIF pixel density |
| `densityUnits` | `0` | 0 = none, 1 = dpi, 2 = dpcm |

## Error codes

| Code | Meaning |
|---|---|
| `0` | OK |
| `1` | Bad SOI — the data does not start with `FFD8` |
| `2` | Truncated input or malformed segment (also: empty input) |
| `3` | Bad frame or scan header — dimensions, sampling factors, spectral selection, scan geometry — or a resource cap exceeded |
| `4` | Unsupported — non-8-bit samples, a component count other than 1 or 3 (e.g. CMYK), lossless or arithmetic SOF, `DAC`, `JFXX` |
| `5` | Missing quantization table |
| `6` | Huffman table missing or malformed |
| `7` | Restart marker missing, out of sequence, or present without `DRI` |
| `8` | Stray byte between markers |
| `9` | Missing EOI |
| `10` | File unreadable (empty path, not found, I/O error) |

There is no bad-quality error: quality is clamped, never rejected.

## Not supported

- 4-component CMYK/YCCK, arithmetic coding, lossless JPEG, 12-bit samples and
  `JFXX` APP0 — rejected with error `4`
- DNL (zero height in SOF) — rejected with error `3`
- Fancy (bilinear) chroma upsampling — nearest neighbour only
- Incremental display of progressive scans — the codec produces the final
  image; rendering and refresh timing belong to the caller
- Thumbnails in the JFIF header — the encoder never writes one

## Behaviour worth knowing

- **Output is not byte-identical to libjpeg.** The encoder builds optimized
  Huffman tables from each scan's own symbol frequencies, because the standard
  Annex K tables cannot code every legal image. The files are fully valid
  JPEG; they just differ from a standard-table encoder.
- **Progressive files are slightly larger** than a run-symbol (`EOBn`)
  encoder would produce: this encoder ends each block with a plain `EOB0`.
- **Run under `silverc`, not `silveri`.** The compiled runtime is the proof
  target. The interpreter mis-evaluates some array-element assignments (a
  runtime bug with a reproducer in SPEC §18) which surfaces in the entropy
  sink, and it cannot resolve `.qs` bundle imports.

## Project layout

```
jpeg/
  jpeg.srp                   QuickSilver project -> build/jpeg.qs
  SPEC.md                    Normative specification
  src/
    jpeg.sr                  Module facade (declaration + index, no logic)
    tables.sr                Zig-zag, Annex K tables, quality scaling
    bitio.sr                 MSB-first bit reader / writer, FF stuffing
    huffman.sr               Canonical decode tables + optimal table build
    dct.sr                   ISLOW inverse DCT, float forward DCT + quantizer
    decode.sr                Marker walk, tables, metadata, JpegImage
    scan.sr                  Entropy decoding (baseline + progressive)
    output.sr                Dequant / IDCT / upsample / colour, packed RGBA
    preproc.sr               Encoder front half (colour, subsample, DCT)
    encode.sr                Encoder back half, segment writer, entry points
  examples/jpegtest/
    demo.sr, demo.srp               Proof suite
    crosscheck.sr, crosscheck.srp   Independent-decoder check
    vector_baseline.jpg             Test vector (baseline JPEG)
    vector_reference.rgba           Reference decode of the vector
```

## Testing

```
copy build\jpeg.qs examples\jpegtest\jpeg.qs
cd examples\jpegtest
silverc demo.srp               # -> build/jpegtest.exe
build\jpegtest.exe             # one PASS/FAIL line per check, exit 0 = all green
```

The suite follows the SPEC §15 test plan: MSB-first bit order, canonical
Huffman and zig-zag; baseline roundtrips (solid, 4:4:4, 4:2:0); quality
monotonicity; grayscale; progressive; restart markers; odd sizes (1×1, 7×7,
17×33) and checkerboards; metadata roundtrip; a battery of corrupt inputs; a
real-world vector against a reference decode; and the memory-lean packed
layout.

**Cross-decoder check.** `crosscheck.sr` compares our decode of the demo's
progressive output against a dump from an independent decoder:

```
silverc crosscheck.srp        # -> build/jpegcross.exe
build\jpegcross.exe
```

It reads `build\external_progressive.jpg` (written by the demo) and
`build\gdi_progressive.rgba`, a raw RGBA dump of that file as decoded by
another JPEG decoder (Windows GDI+ in the recorded run). That dump is not
produced by this repository — supply your own. Without it the check prints
`reference dump absent` and exits 0.
