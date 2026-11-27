# SDL PDF Viewer

A **C11-only application** using **SDL 3.4.20** for borderless fullscreen,
keyboard/mouse input, a visible pointer, and browser launching. The PDF parser,
content interpreter, scanline rasterizer, image placement, link resolver and ink
smoothing are implemented here from scratch. The application has no macOS PDF APIs,
Objective-C, Swift, C++, PDFium, MuPDF or Poppler dependencies. SDL's own platform
backends are upstream code and may use native implementation languages.

## Build on Apple silicon

Install Xcode Command Line Tools if needed (`xcode-select --install`). Dependencies
come from [vcpkg](https://vcpkg.io), which installs the versions pinned in
`vcpkg.json` during configure. Set up vcpkg once per machine:

```sh
brew install cmake ninja pkgconf
git clone https://github.com/microsoft/vcpkg.git ~/Documents/GIT/vcpkg
~/Documents/GIT/vcpkg/bootstrap-vcpkg.sh -disableMetrics
# Add this line to ~/.zshrc so every project can find vcpkg:
export VCPKG_ROOT="$HOME/Documents/GIT/vcpkg"
```

Then build and test:

```sh
cmake --preset release
cmake --build --preset release
ctest --preset release
./build/sdl-pdf-viewer tests/fixtures/demo.pdf
```

To use Homebrew's libraries instead of vcpkg:

```sh
brew install cmake jpeg-turbo zlib giflib libpng
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64 \
  -DCMAKE_PREFIX_PATH="$(brew --prefix jpeg-turbo);$(brew --prefix zlib)"
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

CMake uses an installed SDL3 package (3.4 or newer) when it finds one, such as
Homebrew's `sdl3` or vcpkg's `sdl3`. Otherwise it downloads the exact SDL
**3.4.20** source archive, verifies its SHA-256 and links SDL statically.
zlib, libjpeg/libjpeg-turbo, giflib and libpng are used only for stream and image
decoding; the PDF renderer itself is application code. All are C libraries; vcpkg
links them statically on macOS, while Homebrew's may be dynamically linked. This
builds a command-line executable, not a signed/notarized `.app` bundle.

### Open PDFs from Finder

```sh
./tools/install_macos_app.sh
```

This installs `~/Applications/SDL PDF Viewer.app`, so PDFs can be opened with
right-click > Open With > SDL PDF Viewer. It does not change the default PDF app.
The bundle is a small AppleScript wrapper holding a copy of the viewer, because
Finder delivers files through Apple Events and the viewer reads them from its
command line. Re-run the script after rebuilding. The icon is generated from
`assets/sdl-pdf-viewer.svg`.

## Linux and Windows

The application and renderer use the same portable C code on all platforms.
On Debian/Ubuntu, install `build-essential cmake libjpeg-dev zlib1g-dev libgif-dev libpng-dev` and SDL's
desktop development dependencies (listed in `.github/workflows/build.yml`), then:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
./build/sdl-pdf-viewer file.pdf
```

On Windows, install Visual Studio's C compiler, CMake, and vcpkg, and make sure
your vcpkg clone is up to date (`git pull`) so it has the commit pinned in
`vcpkg.json`. Configure with its toolchain file; vcpkg then installs the
dependencies, including SDL3, automatically:

```sh
cmake -S . -B build -G "Visual Studio 17 2022" -A x64   -DCMAKE_TOOLCHAIN_FILE=F:/GIT/vcpkg/scripts/buildsystems/vcpkg.cmake   -DVCPKG_TARGET_TRIPLET=x64-windows
cmake --build build --config Release --parallel
ctest --test-dir build -C Release --output-on-failure
```

The executable is `build/Release/sdl-pdf-viewer.exe`. With the dynamic vcpkg
triplet it needs `SDL3.dll`, `jpeg62.dll`, `z.dll`, `gif.dll` and `libpng16.dll`;
vcpkg's CMake integration copies them beside the executables automatically.

For an AddressSanitizer build with MSVC, configure a second tree with
`"-DCMAKE_C_FLAGS=/DWIN32 /D_WINDOWS /fsanitize=address"` and
`"-DCMAKE_EXE_LINKER_FLAGS_RELWITHDEBINFO=/debug /INCREMENTAL:NO"`, build with
`--config RelWithDebInfo`, and put `clang_rt.asan_dynamic-x86_64.dll` from the
MSVC `bin/Hostx64/x64` folder beside the executables (or on `PATH`).
The included GitHub Actions workflow configures builds/tests for all three
platforms. That workflow is supplied for running on your repository; its remote
jobs have not been executed as part of this delivery.

For an offline build without an SDL3 package, unpack the verified SDL release
locally and pass `-DFETCHCONTENT_SOURCE_DIR_SDL3=/absolute/path/to/SDL3-3.4.20`.

## Controls

| Action | Input |
| --- | --- |
| Next page | Right, Down, Page Down, Space, N, mouse wheel down |
| Previous page | Left, Up, Page Up, Backspace, P, mouse wheel up |
| Jump 10 pages forward / back | Shift+Right or Shift+Down / Shift+Left or Shift+Up |
| First / last page | Home / End |
| Draw smooth red ink | Hold left or right mouse button and drag |
| Draw an ember arrow | A to start at the pointer; move the mouse; A or left-click to finish |
| Draw a dark yellow box | R to start at the pointer; move the mouse; R or left-click to finish |
| Cancel an arrow or box | Right-click |
| Show clock and page count | Hover in the bottom-right 5% of the PDF page |
| Follow a PDF link | Left-click without dragging |
| Play / pause an animation | Click its small bottom-center icon |
| Type dark blue text at the pointer | T, then type; Shift+Enter for a new line |
| Move the text cursor | Left / Right |
| Finish / cancel text | Enter, Down or a click / Escape |
| Toggle fullscreen | F |
| Quit | Escape or Q |

A four-window-coordinate-pixel drag threshold distinguishes link clicks from
strokes. A click without a drag draws nothing; ink starts only once the mouse
moves past the threshold. Links show a hand cursor. Ink uses midpoint quadratic
smoothing, converted to cubic curves and adaptively flattened. Strokes use a
red brush whose diameter is 0.5% of the output height (about 5 pixels at 1080p,
11 at 2160p): the inner 70% of its radius is solid, with a
smooth cubic fade through the outer 30% and a pixel-filtered edge. Coverage is
combined within each stroke so overlapping segments do not darken its feather.
Like text, the width is measured in physical output pixels, so strokes look the
same relative to the slide at any window size, resolution or display scale.
Press A to begin an ember-orange straight arrow immediately at the current pointer:
its shaft runs from that fixed source to the pointer as the mouse moves,
with an open arrowhead of two wings six brush
diameters long at about 28 degrees (shortened to half the length for short arrows). It
uses the same brush. Press A again or left-click to finish; right-click to cancel.
Press R to begin a dark saturated yellow rectangle outline: one corner stays at
the initial pointer position and the opposite corner follows the mouse. Press R
again or left-click to finish; right-click to cancel. Neither tool requires
holding a mouse button. Switching between A and R discards the unfinished shape
and starts the other at the current pointer. Losing focus cancels a pending shape.
Shift, Ctrl and Command no longer change the drawing tool during a drag.
Ink is clipped to the current page. Ink is discarded on navigation,
resize or fullscreen transitions, and is never written to the PDF. Returning to
a page shows the clean page. The file is opened read-only.

Press T to type text at the mouse pointer: the first line's capitals are
centered vertically on the pointer. Text is dark blue and presentation-sized:
its em size is 7% of the output height (the full screen height in fullscreen),
independent of resolution and display scaling. While typing, every key enters
text instead of acting as a shortcut. Left and Right move the text cursor;
typing inserts at the cursor, Backspace deletes the character before it and
Delete the character after it,
Shift+Enter starts a new line, and Escape discards the text. Enter, Down or a
mouse click finishes it; that click draws no dot and follows no link. Finished text is rasterized into the ink
layer, so it is clipped to the page and cleared together with pen strokes.
Glyphs come from a system TrueType font (Segoe UI or Arial on Windows, Arial or
Helvetica on macOS, DejaVu, Liberation or Noto Sans on Linux). Choose another
with `--font file.ttf` or the `SDL_PDF_VIEWER_FONT` environment variable. The
application's own TrueType reader (`src/text.c`) handles glyf outlines, composite
glyphs, cmap formats 4/12, collections and legacy `kern` pair kerning. The
outlines are filled by the same coverage rasterizer as PDF text. Light vertical
hinting snaps the baseline, x-height and cap height to whole pixels. Horizontal
positions stay fractional. CFF-flavored OpenType (`.otf`) fonts, GPOS kerning and
complex-script shaping are not supported.

Pages are fitted and letterboxed without changing the display resolution.
Mouse coordinates are converted through SDL's high-DPI coordinate conversion
and the inverse PDF page transform, including crop origins and rotation.
Hover within the rightmost 5% and bottommost 5% of the visible PDF page to show
a small black rectangle at its bottom-right corner. Its two white text lines show
the local 24-hour time (`hh:mm`) and current/total page numbers (`x/y`). The text's
em size is 2% of the output height, preserving its relative size across DPI
scales. The clock updates while the mouse is stationary; moving away hides it.
Each vertical mouse-wheel event navigates one page, regardless of scroll distance;
horizontal scrolling is ignored. Wheel navigation is disabled while typing text.

```sh
./build/sdl-pdf-viewer --windowed file.pdf
./build/sdl-pdf-viewer --check file.pdf
./build/sdl-pdf-viewer --render page.ppm --page 2 file.pdf
```

On closing the viewer, the last PDF's absolute path and current page are saved
in SDL's per-user settings directory on Windows, macOS and Linux. Opening that
same PDF again resumes the saved page; a different PDF starts at page 1. Only
the last PDF is remembered. If its saved page no longer exists, it starts at
page 1. An explicit `--page` overrides resuming. `--check` and `--render` do not
read or change the saved position.

`--page` is 1-based. `--check` validates the whole document without initializing
SDL video. `--render` likewise works without a display and exports a 1600×1000
PPM image of the chosen page. Text outlines, filled shapes, strokes and path
clips use coverage antialiasing at native output resolution, including in
headless exports. The scan converter uses eight vertical subpixel samples,
analytic horizontal coverage and an active edge list; solid spans are accumulated
with row differences. Stroke segments, caps and joins are filled together to
avoid overlap seams. There is no resolution-dependent antialiasing cutoff or
full-frame supersampling/downsampling pass. Pen updates touch only the narrow
band around each curve segment.

Page flips are instant in normal use: background threads keep the two pages on
each side of the current one rendered and uploaded as textures, and pages are
only rendered on demand when you jump further or flip faster than they finish.
This holds about nine full-screen pages in RAM and VRAM. Decoded images are kept
for the whole session, up to 2 GiB.

## In-place GIF and APNG animations

Embedded GIF/APNG file attachments play directly within their reserved slide
boxes. Animations start paused on frame 1; click the small play/pause icon at
the bottom center of the box. Playback loops while playing. Each frame advances
at the specified fixed FPS (0.1 to 240), overriding the file's original frame
delays. Multiple animations have independent controls. Resizing preserves playback; leaving a slide and returning starts its animations again
according to their autoplay settings. Ink appears above the animations.

Copy [latex/sdlpdf-animation.sty](latex/sdlpdf-animation.sty) beside your TeX source:

```tex
\usepackage{sdlpdf-animation}

% In the document/frame; the dimensions describe the animation itself.
\fbox{\pdfanimation[fps=12]{5cm}{5cm}{img/yummyslime.gif}}
\fbox{\pdfanimation[fps=24,autoplay=true,interpolation=bicubic]
  {5cm}{5cm}{img/acid_arrow.apng}}
```

The command is `\pdfanimation[options]{width}{height}{file}`. Defaults are
`fps=24,autoplay=false,interpolation=nearest`. Choose `nearest` for crisp pixel
art or `bicubic` for smooth interpolation. The entire image, including transparent
padding in the source, is scaled to the exact supplied width and height. The
surrounding `\fbox` and its padding are outside those dimensions. A frame is
uploaded only when it changes; bicubic kernels and intermediate storage are
reused. Nearest-neighbor scaling uses SDL's texture sampler.

The package uses `attachfile2` and works with XeLaTeX. Its annotation rectangle
records the placement directly, and its subject records the options. It needs
no position files or second TeX pass. Other PDF readers see an ordinary file
attachment. See [latex/README.md](latex/README.md) for details and the compiled
example source [latex/animation-example.tex](latex/animation-example.tex).

Headless `--render` exports the first frames without playback controls. Files are
decoded from their embedded bytes; the viewer does not open attachment filenames
or launch external players. GIF transparency, local palettes, interlacing and
restore-background/restore-previous disposal are supported. APNG supports frame
offsets, SOURCE/OVER blending, all three disposal modes and a separate default
poster image. libpng decodes the reconstructed frame PNGs; no APNG-patched libpng
is required. The [PNG animation specification](https://www.w3.org/TR/png-3/#11AnimationChunks)
and [giflib documentation](https://giflib.sourceforge.net/gif_lib.html) describe
the underlying formats and decoder API.

Decoded animation frame storage is limited to 128 MiB per PDF, 4096 frames per
animation and 16 million pixels per frame. Temporary decode and bicubic working
buffers are additional. Invalid/truncated data, invalid frame bounds and APNG
CRC/sequence errors are rejected.


## Supported PDF subset

| Feature | Support |
| --- | --- |
| File structure | Unencrypted PDF with classic xref tables or xref streams, compressed object streams, generation-aware references |
| Pages | Inherited MediaBox, CropBox, Resources and Rotate; rotations 0/90/180/270 |
| Streams | Uncompressed or FlateDecode; content stream arrays share graphics state |
| Paths | Moves, lines, cubic curves, rectangles, closed/open paths |
| Painting | Nonzero/even-odd fills; solid strokes, butt/round/square caps, miter/round/bevel joins |
| Transforms | Affine transforms for fills, strokes, glyphs, forms and images |
| Colors | DeviceGray, DeviceRGB; interpolated default DeviceCMYK conversion for vector paint |
| Graphics state | q/Q, widths, caps, joins, miter limit; rectangular and arbitrary path clipping |
| Text | Embedded CFF Type 2 outlines; CIDFontType0/Identity-H and simple Type1C encodings; simple Type 1 fonts (built-in or Standard encoding, Differences); simple TrueType fonts with WinAnsiEncoding and a Unicode cmap; PDF widths, text matrices and TJ adjustments |
| Forms | Nested Form XObjects with resources, Matrix and BBox |
| Gradients | Axial and concentric growing radial shadings; exponential and stitching functions |
| Transparency | Constant fill/stroke alpha and luminosity Form soft masks |
| Images | Image XObjects, raw/Flate/JPEG, DeviceGray/DeviceRGB/Indexed and D65 CalRGB |
| Sample depth | Gray/Indexed 1, 2, 4, 8 bits; RGB 8 bits per component |
| Image predictors | TIFF predictor 2 for 8-bit data; PNG predictors 10–15 |
| Image masks | Color-key Mask ranges before Decode; DeviceGray SMask alpha, including Decode inversion and RGB/Gray/CalRGB Matte unblending; resampled to image dimensions |
| Image Decode | Per-component ranges, including inverted samples |
| Links | Direct Dest, GoTo actions, legacy destination dictionaries, destination name trees |
| Browser links | URI actions for HTTP/HTTPS through SDL_OpenURL |

Static images are resampled to the output size with a separable Catmull-Rom
bicubic filter, widened when shrinking so that fine detail averages instead of
aliasing; animations default to nearest-neighbor instead. CFF hints are parsed but no grid fitting is
applied. DeviceCMYK uses a sampled default output conversion table, interpolated
in portable C. It is an explicit approximation, not document-specific ICC color
management. D65 CalRGB images and Indexed palettes with a D65 CalRGB base are
converted through their gamma/matrix into sRGB.
The optional `tools/make_cmyk_table.py` can regenerate the numeric color samples;
it uses a development-time reference library, not a runtime PDF dependency.
Destination view modes (Fit, XYZ, etc.) navigate to the correct page and fit that
whole page. Link hit testing uses the annotation Rect; QuadPoints and annotation
appearance streams are not rendered. Non-navigation actions and additional action
chains are ignored. Links do not trigger JavaScript, file launch, embedded-file
opening, or remote-PDF navigation.

Unsupported features still include composite (CIDFontType2), symbolic and
non-WinAnsi TrueType fonts, WinAnsi/MacRoman-encoded Type 1 fonts, OpenType font programs, non-Identity composite encodings, simple-font encoding overrides,
inline images, CMYK/ICC/Separation images, stencil and explicit image masks, Indexed Matte images,
non-normal blend modes, general transparency group isolation/knockout, arbitrary
radial circle arrangements, dashed strokes, patterns, encryption, hybrid xrefs
and incremental updates. Font clipping modes, CFF arithmetic operators and
some predefined font encodings are also outside the current subset. 

Limits include 64 MiB input/decoded streams, 256 MiB PDF allocation budget,
100,000 object slots, 10,000 pages, bounded nesting, 16 million pixels per source
image, and 64 million samples per render surface. A from-scratch subset parser is
not a replacement for a mature, hardened PDF engine for arbitrary untrusted files.

## Tests and source layout

```sh
# Renderer-only tests, without downloading/building SDL:
cmake -S . -B build-core -DSDL_PDF_VIEWER_CORE_ONLY=ON
cmake --build build-core --parallel
ctest --test-dir build-core --output-on-failure

# Regenerate the included PDF fixtures; Python is not needed to build/run:
python3 tests/make_fixtures.py
python3 tests/make_animation_fixtures.py
```

- `src/pdf.c`: tokenizer, objects/xrefs, page tree, interpreter, font integration,
  forms, gradients, image codecs, predictors, masks and destination/link resolution.
- `src/cff.c`: CFF indexes, dictionaries, charsets, encodings, CID maps and Type 2 outlines.
- `src/type1.c`: Type 1 eexec/charstring decryption, encodings, flex, seac and outlines.
- `src/cmyk_table.h`: sampled numeric data for default DeviceCMYK conversion.
- `src/raster.c`: affine math, path flattening, coverage scanline fills, stroke unions, images
  and cached bicubic resampling.
- `src/brush.c`: pixel-filtered soft brush and per-stroke coverage compositing.
- `src/animation.c`: giflib/libpng decoding, GIF/APNG compositing and FPS clock.
- `src/ink.h`: portable midpoint smoothing and drag threshold.
- `src/main.c`: SDL event loop, fullscreen, high-DPI input, temporary ink, CLI.
- `tests/`: pixel assertions, image orientation/predictor checks, destination
  resolution, cropped/rotated page transforms, malformed input rejection,
  repeated rendering, subpixel coverage/soft-brush checks, and an SDL dummy-driver
  interaction test. `benchmark_render file.pdf width height repetitions` measures
  CPU page rendering without disk output or SDL upload.

Windows smoothing validation: all five CTest suites pass in the x64 Release build,
including small CFF text, fractional fills/clips, translucent stroke joins, taps,
and event-spacing-independent soft strokes. The four renderer-only suites also
pass with MSVC AddressSanitizer. Rendered shape edges and brush output were
visually inspected. On this Windows machine, 30-render
runs at 1280×800 took approximately 7.8 ms/page for the demo, 11.1 ms/page for
vectors and 4.2 ms/page for the CFF fixture. The previous renderer at the viewer's
2× working resolution took 25.0, 19.8 and 13.9 ms/page respectively, excluding its
additional downsampling pass. These are fixture measurements, not a guarantee
for arbitrary documents.

Original delivery validation: Linux build against SDL 3.4.20;
the original four CTest suites and the 116-page acceptance test; headless validation/rendering of the demo; visual inspection
of rendered output; and AddressSanitizer/UndefinedBehaviorSanitizer on the renderer
tests and the attached 116-page PDF. LeakSanitizer could not run under the execution environment's tracing.
Apple silicon compilation, real macOS fullscreen/Retina behavior, physical mouse
input, and system-browser launching remain to be verified on a Mac.

