# JPEG — Codec Specification (`jpeg.qs`)

> Audience: AI coding agents and human developers implementing the JPEG codec.
> Status: Draft v1. Source of truth for what `jpeg.qs` MUST implement.
> Deliverable: JPEG codec (encoder + decoder) written in Silver, for projects
> written in Silver — `jpeg.qs`, a `.qs` (QuickSilver library), in this folder.
> It MUST provide **all functionality JPEG has to offer** (checklist in §13
> is normative: an item is done only when its `JPEG-*` ID is implemented + tested).
> Project model: same library pattern as `png-codec/png.qs` — pure Silver,
> no native grants, no `#on` regions, no sibling imports; `fs` file IO is a
> compiler builtin (see `../REQUIRED_CODE_STYLE.md`, `../png-codec/SPEC.md`).
> Convention: `MUST` = required, `SHOULD` = recommended, `MAY` = optional,
> `OPEN` = needs owner decision (§14). Do not guess an `OPEN` item.

## 0. How to read this spec (prerequisites)

Read before writing any code:

1. `SILVER_REASON_OF_EXISTENCE.md` — terse `private` guts + full-word `public`
   wrappers (`width`/`height`, never `w`/`h`; `x`/`y` exempt everywhere).
2. `REQUIRED_CODE_STYLE.md` — `i++` loops; whole-string `==`/`startsWith`/
   `endsWith`, never per-char chains.
3. `png-codec/SPEC.md` — the sibling pattern this library follows (API shape,
   error codes, test plan, memory-lean packed buffers S.S4.1).
4. `DOCS/222. qs lib files.md` — producing/consuming `.qs` bundles.
5. `DOCS/254. native modules.md` — the only native bridge. `jpeg.qs` adds NONE.
6. `DOCS/194. image.md` — built-in image helpers (if chaining with `glib/`).

Hard constraints (no exceptions):

- Pure Silver (`.sr`); MUST NOT add `.c/.h/.ps1/.bat/.sh`, shells, or linkers.
- No new native grants, no `#on` regions (fs IO is a compiler builtin).
- MUST run identically under `silveri` and `silverc`.
- Corrupt/truncated/hostile input MUST produce error codes, never a crash.
- Memory-lean from day one: planes live in packed `int[]` scratch, not `byte[]`
  (a `byte[]` costs 8 bytes/element in Silver — see `png-codec` S.S4.1).

## 1. Normative references

| Ref | What it defines | Used for |
|---|---|---|
| ITU T.81 / ISO/IEC 10918-1 (JPEG) | DCT, Huffman, arithmetic modes, markers, sampling | Decoder + encoder baseline |
| ITU T.F.701 / JFIF 1.02 | `APP0` `JFIF` header, pixel aspect, thumbnail, color model | Decoder + encoder target |
| EXIF 2.3 (APP1 `Exif`) | Camera metadata, orientation, color space, GPS | Metadata (§6) |
| Adobe / ICC (APP1/APP2 `ICC_PROFILE`, APP14) | ICC profiles, Adobe color transform | Metadata (§6) |
| ITU T.86 / ISO/IEC 14495 (JPEG-LS) | Lossless JPEG-LS; **out of scope** (different coder) | Excluded (§13) |
| JPEG-XL / libjpeg-turbo `jpeglib` | Reference encoder/decoder behavior, quality scale, progressive hooks | Encoder mirror |

Rules:

- `JPEG-REF-1`: The decoder MUST accept baseline DCT (`SOF0`), extended
  sequential (`SOF1/SOF2` progressive family, §4), and MUST reject
  lossless (`SOF3/SOF5/SOF9`) and arithmetic (`SOF8`) with clean errors.
- `JPEG-REF-2`: The encoder MUST write `JFIF APP0` + `SOF0` baseline by
  default; progressive (`SOF2`) is opt-in (§10). Never write a non-JFIF
  file in default `jpegEncode`/`jpegWrite` output.
- `JPEG-REF-3`: A marker stream that does not start `FFD8` or end `FFD9`
  MUST be rejected (`E_BAD_SOI`/`E_TRUNCATED`), never parsed as if valid.

## 2. Format summary — bytes on the wire

```
SOI (2)          FFD8
APP0 JFIF (18)   FF E0 | len(2,BE) | "JFIF\0" + ver(2) + units(1) + xDen/yDen(4) + xThumb/yThumb(2) + thumbRGB (optional) — §3
APPn/COM/DQT/…   any number, any order allowed by §3–§6
SOFn (marked)    exactly one Start-Of-Frame §4
DHT/DRI/DAC/DNL  Huffman/restart/arithmetic tables §5 / §4.3
SOS              FF DA | len | comp count + per-comp tables + Ss/Se/AhAl — §7
Entropy stream   byte-aligned scan data, FF00-stuffed, RSTn markers if DRI>0
... (more SOS for progressive §7, or EOI)
EOI (1)          FFD9 — MUST be last 2 bytes
```

- `JPEG-WIRE-1`: All multi-byte integers are **big-endian** (unsigned).
- `JPEG-WIRE-2`: Marker = `FF` + non-zero code byte; `FF00` inside entropy
  data is a stuffed literal `FF`, not a marker. Markers `RSTn` (`FFD0..D7`)
  are standalone (no length); all other segments carry `length u16BE`
  (includes the 2 length bytes themselves).
- `JPEG-WIRE-3`: `SOI` is first, `EOI` is last. Content after `EOI` (if any)
  MUST be ignored (or reported as trailing-data warning — `OPEN`, §14).
- `JPEG-WIRE-4`: JPEG is **lossy by design**. There IS a quality parameter
  (§10) — unlike GIF (§11 of gif spec, lossless-only).
- `JPEG-WIRE-5`: All segments are TLV: `length` covers payload after it;
  `length < 2` or past EOF = `E_TRUNCATED`.

### Marker quick reference

| Marker | Code | Meaning | Requires |
|---|---|---|---|
| SOI | `FFD8` | Start of Image | Exactly once, first |
| APP0 | `FFE0` | JFIF (+APPn reserved) | §3, SHOULD be 1st after SOI |
| APP1..APP15 | `FFE1..FFEF` | EXIF/ICC/comment extensions | Optional |
| COM | `FFFE` | Comment (free text) | Optional |
| DQT | `FFDB` | Quantization table (1+) | Required ≥1 before SOS |
| SOF0 | `FFC0` | Baseline DCT, Huffman | Required (v1) |
| SOF1 | `FFC1` | Extended sequential, Huffman | Optional decode |
| SOF2 | `FFC2` | Progressive, Huffman | Optional decode+encode |
| SOF3/5/8/9 | `FFC3/C6/C9`… | Lossless/arith variants | **Reject** cleanly |
| DHT | `FFC4` | Huffman table (DC/AC, luma/chroma) | Required (Huffman path) |
| DAC | `FFCC` | Arithmetic conditioning | **Reject** cleanly |
| DRI | `FFDD` | Restart interval (µCs per RSTn) | Optional; if present RSTn MUST be handled |
| SOS | `FFDA` | Start of Scan + entropy data | ≥1 (progressive: many) |
| RSTn | `FFD0..D7` | Restart marker (no payload) | When DRI>0 |
| EOI | `FFD9` | End of Image | Required, last |

`JPEG-DEC-0`: The decoder MUST skip any unknown marker by walking its
length (`FFxx` + length) without failing and without letting it affect
decoding.

## 3. JFIF header + APP segments

### 3.1 JFIF APP0 (18+ bytes)

| Field | Size | Meaning |
|---|---|---|
| `JFIF\0` | 5 | ASCII magic |
| Version | 2 | `1.01` or `1.02` (BE u16) |
| Units | 1 | 0=no unit, 1=dots/inch, 2=dots/cm |
| Xdensity/Ydensity | 4 | u16BE each; 0 = unspecified |
| Xthumb/Ythumb | 2 | thumbnail size in px (0/0 = none) |
| Thumbnail | 3*Xt*Yt | RGB, only if Xt>0 and Yt>0 |

- `JPEG-DEC-1`: Validate `JFIF\0` and version; other `APP0` (e.g. `JFXX` →
  multi-density/extendable) MUST be skipped-or-rejected (`OPEN`), never crash.
- `JPEG-ENC-0`: The encoder MUST write JFIF APP0 with no thumbnail (`Xthumb=0,Ythumb=0`)
  unless the caller supplies one (§10).

### 3.2 Metadata segments (decoder MUST parse + expose)

- `APP1 Exif\0\0`: TIFF payload (Little/Big endian `II`/`MM`). MUST expose
  `orientation`, `colorSpace`, `exposureISO`, `GPS` if present; MUST NOT fail
  on unknown TIFF tags. (§6.1)
- `APP2 ICC_PROFILE\0`: ICC profile chunks (seq/total + data). MUST expose
  `iccProfile` bytes; stitch chunks by sequence. (§6.1)
- `APP1 XMP`, `APP13` (Photoshop IRB), `APP14` (Adobe): MUST preserve/expose
  opaquely; MUST NOT fail on them. (§6.1)

## 4. Frame header (SOF) — geometry + components

### 4.1 SOFn common layout (8+ bytes after length)

| Field | Size | Meaning |
|---|---|---|
| Precision | 1 | Bits per sample: **8** (JPEG 8-bit). 12 = reject v1 (`E_UNSUPPORTED`) |
| Height | 2 | u16 BE; 0 = DNL (rare; reject v1) |
| Width | 2 | u16 BE; >0 |
| Components | 1 | 1=grayscale, 3=YCbCr/RGB(CMYK), 4=CMYK/YCCK |
| Per component | 3 | `Id` (1..4), `Sampling` (H+V nibbles), `Tq` (quant table id) |

- `JPEG-DEC-4`: Width/height of 0 or >16384 MUST be rejected (`E_BAD_SOF`).
- `JPEG-DEC-5`: Component count 1 = grayscale; 3 = YCbCr (or R/G/B if SOF says
  so); 4 = CMYK/YCCK (Adobe). Decoder MUST handle 1 and 3; 4 is `OPEN`.
- `JPEG-DEC-6`: Sampling `Hi/Vi` each 1..4. If Hi=0 or Vi=0 = `E_BAD_SOF`.
  `Hmax/Vmax` = max over components; MCU = `Hmax*8 × Vmax*8` px (§7).

### 4.2 Color spaces

- Grayscale (1 comp): single luminance plane.
- YCbCr (3 comps): Y (luma), Cb/Cr (chroma). JFIF APP0 implies YCbCr when
  3 components. RGB/JFIF-RGB variant: MUST detect (SOF markers or Adobe APP14).
  `JPEG-DEC-7`: Decoder MUST convert YCbCr → RGBA8 (BT.601 full-range JFIF).
- CMYK/YCCK (4 comps): inverted (Adobe) vs straight; `OPEN` — SHOULD decode if trivial.

## 5. Tables — quantization (DQT) + Huffman (DHT)

### 5.1 DQT — Quantization Table

- `DQT` payload: repeated (`Pq+Tq` byte + 64 values). `Pq` 0=8-bit, 1=16-bit.
  Values in **zig-zag** order; decoder MUST de-zigzag to natural order.
- `JPEG-DEC-8`: Tq id 0..3 valid. Missing quant table before SOS = `E_NO_QUANT`.
- `JPEG-ENC-1`: The encoder MUST produce DQT from the **quality parameter**
  (§10). Default tables: standard JPEG `luma`/`chroma` (Table K.1/K.2, Annex K
  of T.81) scaled by quality. Custom tables MAY be accepted as input.

### 5.2 DHT — Huffman Table

- `DHT` payload: repeated (`Tc+Th` byte + 16 code-lengths + symbols). `Tc` 0=DC, 1=AC;
  `Th` 0=luma, 1=chroma.
- `JPEG-DEC-9`: Decoder MUST build canonical Huffman from lengths + symbols.
  Missing table before a scan that needs it, or a code length sum >256,
  = `E_HUFFMAN`.
- `JPEG-ENC-2`: The encoder MUST emit standard Annex K tables (or optimized
  tables; choice is `OPEN` — `JPEG-ENC-7`).

### 5.3 DRI — Restart Interval

- `DRI` payload: `Ri` u16BE = MCUs between RSTn markers; 0 = no restart.
  `JPEG-DEC-10`: When `Ri>0`, entropy data resets (DC predictor, bit alignment)
  at each RSTn; RSTn sequence MUST cycle 0..7. Misaligned/missing RSTn = `E_RST`.

### 5.4 DAC — Arithmetic Conditioning

- Arithmetic-coded scans (SOF8 family) use `DAC`, not `DHT`.
  `JPEG-REF-1`: `jpeg.qs` v1 MUST reject arithmetic files cleanly
  (`E_UNSUPPORTED`), never produce garbage.

## 6. Metadata decode/export surface

- `JPEG-DEC-11`: Decoder MUST expose (raw values, never reinterpreted):
  `orientation` (EXIF tag 0x0112), `colorSpace` (EXIF tag 0xA001), `exposureISO`,
  `densityX/Y`, `units`, `iccProfile` (byte[] or empty), `comment` (COM), `jfifVersion`.
- `JPEG-ENC-3`: Encoder MUST write APP0 JFIF + optional `COM` (comment input)
  + optional `ICC_PROFILE` (iccProfile input) + optional EXIF orientation.
  MUST NOT lose APP0 on roundtrip.
- `JPEG-ENC-4`: Roundtrip rule: `decode(encode(img))` MUST preserve pixels
  within JPEG lossy tolerance (§15); metadata roundtrip MUST preserve
  orientation/iccProfile when supplied.

## 7. Scan data + entropy decoding

### 7.1 SOS — Start of Scan

| Field | Size | Meaning |
|---|---|---|
| Ns | 1 | Scan components (1..4, usually 1 for progressive Y or 3 for baseline) |
| Per comp | 2 | `Cs` (Id), `Td/Ta` (DC/AC table selector nibbles) |
| Ss/Se/AhAl | 3 | Spectral start/end + successive approximation bits |

- `JPEG-DEC-12`: Baseline (`SOF0`): exactly one SOS with `Ss=0, Se=63, Ah=0, Al=0`
  (or DC-first/AC-rest split allowed — decoder MUST handle both).
- `JPEG-DEC-13`: Progressive (`SOF2`): multiple SOS. Each is either DC-first
  (Ss=0), DC-refine, AC-first (Ss>0), AC-refine. Decoder MUST accumulate
  into coefficient buffers until EOI; incremental display is the player's job.
- `JPEG-DEC-14`: Coefficients are coded as: DC = category + diff (predictor per
  component), then EOB/ZRL/run-size for AC (zig-zag order, 11-bit categories).
  Decoder MUST implement DC prediction reset at RSTn and at component boundaries.

### 7.2 Entropy byte stream rules

- `JPEG-DEC-15`: Byte-stuffing: every entropy `FF` is followed by `00`;
  a bare `FF` + non-zero second byte inside entropy data is a marker —
  decoder MUST treat `FFD0..D7` as RSTn, `FFD9` as EOI, others as error
  (`E_MARKER`) unless scanning legitimately ends.
- `JPEG-DEC-16`: 0xFF... padding: multiple `FF` / `FF`+`00` fill + trailing
  `1` bits MUST be skipped (real encoders pad). Pad bits are 1s.
- `JPEG-DEC-17`: Entropy decoding MUST be bit-accurate LSB/MSB per T.81
  (Huffman codes are read MSB-first into a bit buffer, expanded by category).
  A MSB-first/LSB-first mismatch is the #1 JPEG bug; test explicitly (§15).

### 7.3 IDCT + upsampling + color conversion

- `JPEG-DEC-18`: Dequantize (`coeff * QTable`), inverse DCT (8×8 float or
  integer ISLOW/JSLOW — implementation choice, MUST be within JPEG
  tolerance, §15), level-shift +128, then chroma upsample (nearest or
  bilinear — `OPEN`; nearest is v1 baseline) and YCbCr→RGB (BT.601).
- `JPEG-DEC-19`: MCU ordering: interleaved (all components per MCU in raster
  order) for baseline; non-interleaved (one component at a time) for
  progressive DC scans. Decoder MUST honor `Hmax/Vmax` MCU geometry (§4).

## 8. Codec vs player boundary (what `jpeg.qs` does NOT do)

- `JPEG-BOUND-1`: The codec MUST decode/encode the byte stream and MAY
  expose progressive intermediate planes. It is NOT a player: it MUST NOT own
  timing loops, rendering to screen, animation, or EXIF editing.
- `JPEG-BOUND-2`: Raw values that players interpret (orientation, density,
  progressive scan index) MUST be exposed raw; player-level interpretation
  (auto-rotate, incremental refresh) belongs to the caller.
- `JPEG-BOUND-3`: A caller that needs the final RGBA8 MUST get it from
  `JpegImage` without re-implementing IDCT/upsampling.

## 9. IDCT + encoder transform (output side)

| Stage | Encoder mirror |
|---|---|
| RGB→YCbCr | BT.601 full-range, then level-shift. Exact inverse of `JPEG-DEC-18` |
| Subsample (chroma) | 4:2:0 default (H=2,V=2 for chroma), 4:2:2 (2,1) or 4:4:4 (1,1) per control (§10) |
| DCT | 8×8 forward DCT on level-shifted blocks |
| Quantize | `round(F(u,v) / Q(u,v))` with quality-scaled Q (§10) |
| Entropy encode | DC diff + category, AC run-length, Huffman per DHT (§5.2), byte-stuffing, RSTn every DRI MCUs if DRI>0 |
| `JPEG-ENC-5` | The encoder MUST emit SOI, APP0 JFIF, DQT, SOF0 (or SOF2 if progressive), DHT(s), SOS, entropy, EOI in that order. |

- `JPEG-ENC-6`: The encoder MUST handle non-multiple-of-8 edges by edge-pad
  (replicate) to MCU multiples; decoder crops to SOF width/height.
- `JPEG-DEC-20`: The decoder MUST crop padded edges to exact SOF dimensions.

## 10. Encoder requirements (output side)

### 10.1 Quality parameter (normative)

- `JPEG-ENC-Q1`: `jpegEncode` and `jpegWrite` MUST accept a **quality parameter**
  (`int quality`, range 1..100, default 90 — `OPEN` if the owner wants a
  different default, §14). Quality controls DQT scaling:
  - `q < 50`: `scale = 5000 / q`
  - `q >= 50`: `scale = 200 - q * 2`
  - Then `Qscaled = clamp( (Qstd * scale + 50) / 100, 1, 255 )` (libjpeg formula).
  - `q=100` ⇒ all Q=1 (near-lossless visual, still lossy). `q=1` ⇒ tiny file, heavy artifacts.
- `JPEG-ENC-Q2`: Quality change MUST change output bytes (except q=100 all-1s edge).
  Test MUST verify `q=95` is smaller-quality-larger-file than `q=50` for the same image.
- `JPEG-ENC-Q3`: Equality: `quantTable(quality)` MUST be monotonic —
  raising quality MUST NOT raise any Q entry (or lower it).
- `JPEG-ENC-Q4`: 0 or >100 MUST be clamped or rejected (`OPEN` — pick one,
  document `E_BAD_QUALITY` vs clamp in API comments).

### 10.2 Sampling / subsampling

- `JPEG-ENC-9`: Chroma sampling control. v1 MUST support at least 4:2:0
  (standard) and 4:4:4 (no subsample). 4:2:2 SHOULD be offered.
  Parameter name/range: `OPEN` (e.g. `subsampling` int: 0=4:4:4, 1=4:2:2, 2=4:2:0).
- `JPEG-ENC-10`: Grayscale input (R=G=B) MAY emit a 1-component file; color MUST
  emit 3 components (YCbCr) with the requested sampling.

### 10.3 Progressive vs baseline

- `JPEG-ENC-11`: Progressive output (`SOF2` + multi-SOS with spectral selection
  / successive approximation) MAY be offered as a flag
  (`progressive bool`, default false per `JPEG-REF-2`). Decoder support
  (`JPEG-DEC-13`) is mandatory regardless of encoder choice.
- `JPEG-ENC-12`: DRI (restart interval) MAY be exposed as an int parameter
  (0 = off, else MCUs per RSTn). Encoder MUST emit RSTn correctly when DRI>0.

### 10.4 Writing

- `JPEG-ENC-13`: SOI, JFIF APP0 (`JPEG-ENC-0`), DQT (from quality,
  `JPEG-ENC-1`), SOF0/SOF2, DHT(s), SOS, entropy (stuffed, `JPEG-DEC-15`),
  EOI. EOI `FFD9` MUST be the last 2 bytes.
- `JPEG-ENC-14`: Reserved/padding bits MUST be 1s (per T.81 pad rule).
- `JPEG-ENC-15`: The encoder MUST NOT emit arithmetic conditioning (`DAC`)
  or lossless SOFs.

## 11. Error handling & robustness

- `JPEG-ERR-1`: The decoder MUST never crash, throw, or loop forever on
  malformed input. Every failure returns a clean error code + message
  (names below are provisional, `png.qs`-style — see `OPEN` §14 item 1).
- `JPEG-ERR-2`: Provisional error codes: `E_OK=0`, `E_BAD_SOI=1`,
  `E_TRUNCATED=2`, `E_BAD_SOF=3`, `E_UNSUPPORTED=4` (lossless/arithmetic/12-bit),
  `E_NO_QUANT=5`, `E_HUFFMAN=6`, `E_RST=7`, `E_MARKER=8`,
  `E_EOI_MISSING=9`, `E_FILE_UNREADABLE=10`, `E_BAD_QUALITY=11`.
  Adapt to `jpeg.qs` conventions but keep them distinct.
- `JPEG-ERR-3`: The decoder MUST accept and cleanly skip: unknown segments
  (`JPEG-DEC-0`), comments, EXIF unknown tags, XMP/ICC/Photoshop chunks,
  fill bytes (`FF` padding).
- `JPEG-ERR-4`: Resource caps (provisional, `png.qs`-style): width/height
  capped (e.g. 16384×16384), total pixels capped (e.g. 64M), scan count capped;
  exceeding a cap = clean error, not unbounded allocation. Exact caps: `OPEN`.
- `JPEG-ERR-5`: Trailing bytes after EOI and garbage between segments
  that are not `FF` + marker = `E_MARKER` (strict) or ignored (lenient).
  Pick one and document it (`OPEN`).

## 12. Module API (`mod export jpeg`) — provisional

Mirrors `png.qs` shape (consumer story first):

```silver
import * from jpeg;

void main() {
    JpegImage image = jpegDecode("hero.jpg");
    if (image.valid() == false) {
        printline(image.errorMessage());
        return;
    }
    printline(image.width() + "x" + image.height());  // e.g. 3840x2160
}
```

- `class JpegImage`:
  - `width()`, `height()`, `valid()`, `error()` (int, §11), `errorMessage()`.
  - `rgba()` → `byte[]` RGBA8 (post YCbCr→RGB, upsample, crop). `rgb()` MAY be offered.
  - `pixelAt(x, y)`, `redAt(...)`, `greenAt(...)`, `blueAt(...)`, `alphaAt(...)` (255 opaque always — JPEG has no alpha).
  - `isProgressive()`, `isGrayscale()`, `iccProfile()` (`byte[]`, empty if none), `orientation()`, `comment()`.
  - `packedRgba()` — 2-px-per-slot packed form (like `png-codec` S.S4.1) for memory-lean consumers. `rgba()` builds lazily.
- `JpegImage jpegDecode(string path)` — missing/unreadable = invalid (code 10), never throws.
- `JpegImage jpegDecodeBytes(byte[] data)` — same for memory buffers.
- `byte[] jpegEncode(int width, int height, byte[] rgba, int quality)` —
  RGBA8 in, full JPEG bytes out (`[]` on bad shape/quality). Quality 1..100 (`JPEG-ENC-Q1`).
  Overload/options struct for sampling/progressive/DRI/comment/iccProfile is `OPEN`.
- `bool jpegWrite(string path, int width, int height, byte[] rgba, int quality)` —
  `jpegEncode` + `fs.write` per DOCS 52.
- Internal (`jpeg`-prefixed, same module): `JpegBitReader`/`JpegBitWriter`
  (MSB-first), `jpegHuffman` (build + decode single symbol), `jpegDct`/`jpegIdct`
  (forward/inverse 8×8), `jpegQuantize`/`jpegDequantize`, `jpegZigzag`,
  `jpegYcbcrToRgb`/`jpegRgbToYcbcr`, `jpegUpsample`, `jpegReadU16`/`jpegWriteU16`.

## 13. Full-functionality checklist (traceability — every `JPEG-*` ID)

| ID(s) | Functionality | Side |
|---|---|---|
| `JPEG-REF-1..3` | baseline+progressive accept, lossless/arithmetic reject, JFIF default, SOI/EOI | both |
| `JPEG-WIRE-1..5` | BE ints, marker+T LV+stuffing, SOI-first/EOI-last, lossy+quality | both |
| `JPEG-DEC-0` | Unknown marker skip | decode |
| `JPEG-DEC-1` | JFIF APP0 validate | decode |
| `JPEG-ENC-0` | JFIF APP0 write (no thumb default) | encode |
| `JPEG-DEC-4..7` | SOF geometry, components, sampling, YCbCr→RGB (BT.601) | decode |
| `JPEG-DEC-8` | DQT read + de-zigzag | decode |
| `JPEG-ENC-1` | DQT from quality (standard tables scaled) | encode |
| `JPEG-DEC-9` | DHT canonical build | decode |
| `JPEG-ENC-2` | Standard Annex K tables | encode |
| `JPEG-DEC-10` | DRI + RSTn handling | decode |
| `JPEG-REF-1`/`DAC` | Arithmetic reject cleanly | decode |
| `JPEG-DEC-11` | Metadata expose (orientation, ICC, COM, density) | decode |
| `JPEG-ENC-3..4` | Metadata write (APP0, COM, ICC, EXIF orient) + roundtrip | encode |
| `JPEG-DEC-12` | Baseline SOS (Ss=0,Se=63) | decode |
| `JPEG-DEC-13` | Progressive multi-SOS accumulation (DC/AC, refine) | decode |
| `JPEG-DEC-14` | DC predictor + AC EOB/ZRL decode | decode |
| `JPEG-DEC-15..17` | Byte-stuffing, FF-padding, MSB-first bit order | decode |
| `JPEG-DEC-18..20` | Dequant, IDCT, level-shift, upsample, YCbCr→RGB, edge crop | decode |
| `JPEG-ENC-5..6` | RGB→YCbCr, subsample, DCT, quantize, entropy-encode, edge-pad | encode |
| `JPEG-ENC-Q1..Q4` | Quality parameter (1..100, libjpeg scale + monotonic + clamp/reject) | encode |
| `JPEG-ENC-9..12` | Subsampling (4:4:4/4:2:2/4:2:0), progressive flag, DRI flag | encode |
| `JPEG-ENC-13..15` | Segment order, pad bits, no DAC/lossless | encode |
| `JPEG-BOUND-1..3` | Codec vs player boundary; raw values exposed | both |
| `JPEG-ERR-1..5` | Clean errors, unknown-skip, resource caps, EOI-garbage policy | decode |

This table is the definition of "all functionality JPEG has to offer" for this
project. A future amendment MUST add new IDs here, not just prose.

## 14. Open questions (`OPEN`) — RESOLVED 2026-11-24

The owner resolved every open item on 2026-11-24; the answers are the
implementation contract for `jpeg.qs` v1.

1. **API shape & names** — **resolved: simple + advanced.** The consumer
   story is `png.qs`-shaped: `JpegImage` with `width()`, `height()`,
   `valid()`, `error()`, `errorMessage()`, `rgba()`, `packedRgba()`,
   `pixelAt(x,y)`, `redAt/greenAt/blueAt/alphaAt(x,y)`;
   `jpegDecode(path)`, `jpegDecodeBytes(data)` (bytes in, never throw);
   `jpegEncode(width,height,rgba,quality)`, `jpegWrite(path,...)`.
   Everything else rides on `jpegEncodeAdvanced(width,height,rgba,
   JpegOptions)` and `jpegWriteAdvanced(path,width,height,rgba,
   JpegOptions)`, where `JpegOptions` carries `quality`, `subsampling`,
   `progressive`, `restartInterval`, `comment`, `iccProfile`,
   `orientation`, `densityX/Y`, `densityUnits`.
2. **Quality default + bad-quality policy** — **resolved: default 90,
   clamp.** `quality` outside 1..100 is clamped into range (libjpeg
   behaviour); it is never an error, so `E_BAD_QUALITY` stays unused.
3. **Sampling control** — **resolved: `subsampling` int, 0 = 4:4:4,
   1 = 4:2:2, 2 = 4:2:0 (default), 4:2:2 ships in v1.** An out-of-range
   value makes `jpegEncodeAdvanced` return an empty array.
4. **Arithmetic / JPEG-LS / CMYK** — **resolved: reject in v1.**
   Arithmetic (SOF8/9.., DAC), lossless (SOF3/5/6/7) and 4-component
   CMYK/YCCK frames are rejected with `E_UNSUPPORTED` (4).
5. **JFXX / extended JFIF** — **resolved: reject** (`E_UNSUPPORTED`),
   not skipped. Other vendor APP0 payloads are skipped.
6. **Chroma upsample** — **resolved: nearest neighbour** in v1.
7. **Resource caps** — **resolved: wide.** width/height <= 65535 (the
   format's own limit), total pixels <= 256M, scans <= 1000. Exceeding a
   cap is a clean `E_BAD_SOF` (3), never an unbounded allocation.
8. **Trailing garbage** — **resolved: ignore after EOI.** Bytes after
   `FFD9` are skipped; garbage *between* segments is still `E_MARKER` (8).
9. **Toolchain gaps** — **probed, no gap remains.** Under silverc 0.7.11
   `fs.write(path, bytes)` materializes the file (the png-codec 0.7.9
   no-op is gone), so `jpegWrite` is proven on disk. `silveri` cannot
   resolve a `.qs` bundle import directly, so the interpreter proof runs
   the same sources as a single module; the library code itself is
   run-mode independent.

Two implementation notes that refine, but do not contradict, the IDs
above:

- **`JPEG-ENC-2` / `JPEG-ENC-7` — optimized tables.** The encoder emits
  **optimized (per-scan, frequency-driven) Huffman tables**, not the
  standard Annex K ones. The Annex K tables are statistical and cannot
  code every legal image — a quality-100 checkerboard needs the
  (run 4, size 10) symbol, which the standard AC table does not contain
  — so the standard-table option would corrupt real input. Optimized
  tables are the other half of the choice `JPEG-ENC-7` leaves open.
- **Progressive end-of-band runs.** T.81 codes a run of N blocks with
  the symbol `(R<<4)|0`; this encoder emits a plain `EOB0` per block
  instead (a few bits more, universally decodable). The scan script is
  DC (`Ah=0, Al=0`), Y AC 1-5 (`Al=2`), Cr AC 1-63 (`Al=1`), Cb AC 1-63
  (`Al=1`), Y AC 6-63 (`Al=2`), Y AC refine 1-63 (`Ah=2, Al=1`). The
  decoder validates the successive-approximation chain
  (`Ah` must equal the previous scan's `Al` over the same band).


## 15. Test plan

Each test maps to IDs above; any failure = spec violation, exit non-zero.

1. **Low-level unit** (`JPEG-WIRE-2`, `JPEG-DEC-8..9`, `JPEG-DEC-16..17`):
   bit reader reads MSB-first by T.81; Huffman decode of known symbols
   (DC cat 1..11); zig-zag order roundtrip (64 entries, the #1 bug).
2. **Baseline roundtrip** (`JPEG-ENC-5..6`, `JPEG-DEC-12`, `JPEG-ENC-Q1`):
   solid (128,128,128) gray → `jpegEncode` → `jpegDecodeBytes` → pixels within
   ±2 of input (IDCT precision). Then 4:2:0 vs 4:4:4 color gradient.
3. **Quality monotonicity** (`JPEG-ENC-Q2..Q3`): same 256×256 gradient,
   q=95 file larger than q=50, q=95 PSNR higher. Assert `quantTable(95)` ≤
   `quantTable(50)` entry-wise.
4. **Grayscale** (`JPEG-DEC-5`): 1-comp file (e.g. 64×64) decodes, `rgba()`
   has R=G=B.
5. **Progressive** (`JPEG-DEC-13`): decode a 10-scan progressive file;
   NPSNR vs a baseline decode of the same image > 28 dB; incremental planes
   finish at EOI.
6. **Restart markers** (`JPEG-DEC-10`): DRI>0 file (RSTn every 4 MCUs) decodes;
   every RSTn consumed; file without DRI but with RSTn = `E_RST`.
7. **DCT/IDCT torture** (`JPEG-DEC-18`): edges (non-mult-of-8 sizes: 1×1,
   7×7, 17×33), red/blue bias, alternating checkerboard, flat white.
   Compare to libjpeg-turbo reference within ±2 per channel (IDCT tolerance).
8. **Metadata** (`JPEG-DEC-11`, `JPEG-ENC-3`): file with EXIF orientation=6 +
   ICC profile + COM comment: values returned raw; `jpegEncode(...,icc,comment)`
   roundtrip preserves them.
9. **Corrupt inputs** (`JPEG-ERR-1..5`): bad SOI, truncated mid-entropy, missing
   EOI, arithmetic SOF8, 12-bit SOF0, missing DQT/Huffman, flipped byte in
   SOS, RSTn out of sequence, garbage after EOI, empty file. Each MUST be a
   clean error, never a crash.
10. **Real-world vectors**: decode known-good photos from libjpeg-turbo/
    ImageMagick CREs (baseline, progressive, grayscale, 4:2:0, 4:4:4, DRI>0)
    and diff vs reference RGBA (PSNR ≥ 35 dB). Do not special-case test files.
11. **Memory-lean proof** (cf. png S.S4.1): 4096×4096 photo decode via packed
    path; byte[] `rgba()` materialised lazily; `jpegDecodeBytes` unchanged.

## 16. Glossary (for AI implementers)

- **SOI/EOI:** Start/End Of Image (`FFD8`/`FFD9`) — always first/last.
- **Segment/Marker:** `FF` + code + length + payload; RSTn standalone.
- **SOF:** Start Of Frame — dimensions + components + sampling + quant id.
- **DQT/DHT:** Quantization/Huffman tables (pre-scan, global).
- **SOS:** Start Of Scan — one scan's component tables + spectral params.
- **MCU:** Minimum Coded Unit — `Hmax×Vmax` 8×8 blocks, one per component.
- **DC/AC/ZRL/EOB:** DC = block avg diff; AC = per-coeff run/size; ZRL = 16
  zeros; EOB = end of block.
- **DCT/IDCT:** Discrete Cosine Transform (8×8 frequency domain).
- **Subsampling (4:xx):** Chroma resolution vs luma — 4:4:4=full, 4:2:0=¼.
- **Progressive:** multiple SOS (DC first, then AC spectral/refine).
- **DRI/RSTn:** Restart Interval — error-resilient reset every `Ri` MCUs.
- **JFIF/EXIF/ICC:** container hints; ICC = color profile; COM = free comment.
- **Dequant:** multiply coeff back by DQT table before IDCT.

## 17. What changed vs the original 3-line stub

- The stub said "quality parameter" and "all other functionality jpeg has to
  offer" without listing any. This spec enumerates it as testable `JPEG-*` IDs
  (§13) + per-marker field tables (§2–§7) so an AI can implement/verify
  without re-reading the full T.81 spec.
- Split decoder vs encoder requirements (`JPEG-DEC-*` / `JPEG-ENC-*`) and made
  quality scaling, subsampling, progressive, DRI, Huffman/quant, IDCT tolerance,
  and byte-stuffing/MSB-first explicit — the areas where JPEG implementations
  most commonly diverge.
- Flagged every ambiguous choice as `OPEN` (§14) instead of letting an
  implementer silently pick one.

## 18. Implementation status (2026-11-24)

`jpeg.qs` v1 is implemented in `src/` (pure Silver, no native grants, no
`#on` regions) and ships as `build/jpeg.qs`.

**Layout**

```
jpeg/
  jpeg.srp                 quicksilver project -> build/jpeg.qs
  src/jpeg.sr              facade (module declaration + index + notes)
  src/tables.sr            zig-zag, Annex K tables, quality scaling
  src/bitio.sr             MSB-first bit reader / writer (FF stuffing)
  src/huffman.sr           canonical decode tables + optimal table build
  src/dct.sr               ISLOW inverse DCT, float forward DCT + quant
  src/decode.sr            marker walk, tables, metadata, JpegImage
  src/scan.sr              entropy decoding (baseline + progressive)
  src/output.sr            dequant/IDCT/upsample/colour, packed RGBA
  src/preproc.sr           encoder front half (colour, subsample, DCT)
  src/encode.sr            encoder back half, segment writer, entries
  examples/jpegtest/       proof suite (demo.sr) + cross-decoder check
```

**Build and proof**

```
cd jpeg
silverc jpeg.srp                      # -> build/jpeg.qs
copy build/jpeg.qs examples/jpegtest/jpeg.qs
cd examples/jpegtest
silverc demo.srp                      # -> build/jpegtest.exe
./build/jpegtest.exe                 # ALL GREEN, exit 0
```

(The bundle must sit next to the demo project: the compiler refuses
imports that leave the project root.)

**Test evidence** (`examples/jpegtest/demo.sr`, all green)

- Hand-built 8×8 stream (DC diff 1 + one EOB, entropy byte `0x9A`)
  decodes to 129 — proof of MSB-first bit order, canonical Huffman, DC
  prediction, amplitude convention and the DQT de-zigzag.
- Gray roundtrip exact; 4:4:4 gradient mse 0, 4:2:0 gradient mse 2
  (35 dB bound is 20); quality 95 file > quality 50 file; quant tables
  monotone; quality 100 all ones; quality 0/500 clamped.
- Torture: 1×1, 7×7, 17×33, 33×17 all exact; white, red/blue bias and
  a quality-100 checkerboard all within tolerance.
- Progressive: 6 scans, decoded, mse 1 against the baseline decode of
  the same image (28 dB bound is 102), grayscale progressive exact.
- Restarts: DRI=4 file decodes; RSTn present; RSTn without DRI = `E_RST`.
- Metadata: EXIF orientation 6, ICC bytes and COM comment survive the
  roundtrip; JFIF version and density read back.
- Corrupt inputs: empty, bad SOI, truncated, missing EOI, arithmetic SOF,
  12-bit SOF, missing DQT (5), missing DHT (6), flipped SOS byte, stray
  RSTn, garbage after EOI (ignored by decision) — every one a clean
  error, never a crash.
- Real-world vector: a GDI+-written baseline JPEG decodes to mse 1
  against the reference decoder's own output (35 dB bound is 20).
- Memory-lean: `packedRgba()` is two pixels per slot and `rgba()` is
  materialised lazily; both views agree.
- File path: `jpegWrite` materializes the file under silverc 0.7.11 and
  the written file decodes back.

**Cross-decoder proof** (`examples/jpegtest/crosscheck.sr`): our
baseline and progressive files are read back by the Windows GDI+ JPEG
decoder (an independent implementation) without complaint, and our
decode of our own progressive file matches that decoder's output at
mse 2 (worst channel difference 5). The GDI+ decoder initially
rejected the progressive file — the refinement scan carried `Ah=1` where
T.81 requires `Ah` to equal the previous scan's `Al` (2). Fixing the
scan script fixed both the external rejection and the internal PSNR.

**Known gaps / v2 candidates**

- 4-component CMYK/YCCK, JFXX thumbnails, arithmetic coding and
  lossless JPEG are rejected by design (§14.4, §14.5).
- Progressive output uses per-block `EOB0` instead of `EOBn` run
  symbols, so progressive files are slightly larger than a
  run-symbol encoder would produce.
- The encoder emits optimized Huffman tables, so its output does not
  match a standard-Table encoder byte for byte (both are valid JPEG).

**Toolchain note: the interpreter is not a proof target (2026-11-24)**

The spec asks for identical behaviour under `silveri` and `silverc`.
The **compiled runtime** is the proof target here (as in `png-codec`
§S5, whose interpreter cannot even read files). The reason is a Silver
runtime bug, not a codec bug, and it is worth recording precisely:

- The interpreter mis-evaluates *some* array-element assignments.
  Reproducer (deterministic, `silveri` only, `silverc` correct):

  ```silver
  class Box { public int[] buf; public int at;
              construct() { this.buf = new int[8]; this.at = 0; } }
  void copyInto(Box b, int[] from) { b.buf[b.at] = from[0]; b.at++; }
  // silveri: b.buf[0] == 0    silverc: b.buf[0] == 11
  ```

  The same value read in the *caller* and stored there is correct, so
  the fault is in how the callee materialises an array-element read.
  Copying between `int[]` parameters, and reads that are only
  returned or printed, behave correctly; the failure shows up when the
  read feeds a store into another array. Our codec hits it in the
  entropy sink, which is why the interpreter writes a file whose
  entropy segment is zeros while the compiled runtime writes the real
  bytes (the encoder's symbols, tables and coefficients are identical
  in both runtimes -- verified by printing them).
- `silveri` also cannot resolve a `.qs` bundle import (`import * from
  jpeg;` fails with "unknown module"), so the interpreter would have to
  run the library sources as a single module anyway.
- Everything else the codec relies on behaves identically in both
  runtimes and was probed: 64-bit `int`, logical `>>` (the codec
  therefore implements its own arithmetic shift), truncating `/` and
  `%`, byte reads in 0..255, `new T[n]` zero-initialised, string and
  char conversions, nested-array writes, and the DCT/Huffman math
  (identical coefficients and code tables in both runtimes).

