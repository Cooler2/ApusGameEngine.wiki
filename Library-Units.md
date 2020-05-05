### Key Units

* **MyServis**- large set of useful functions: type conversion, file operations, logging etc (like SysUtils).

* **Structs**- some useful structures: Hash, Tree etc.

* **EventMan**- events bus system used to a) dynamically link different parts/components, b) inter-thread communication (including sending delayed signals).

* **CrossPlatform** - polyfill unit for platform/compiler compatibility (probably you won't need to use it directly).

### Specific units

* **AnimatedValues** - simple object encapsulating value that changes over time upon external requests. Very useful for transitions and interactive animations.

* **ControlFiles2** - API for use of secure hierarchical configuration files (.ctl). These files can be in readable (text) or binary (encrypted) form, and the data is decrypted "on fly" so never accessible in memory. CTL files can be used instead of XML or INI files.

* **Logging** - more advanced logging (than MyServis provide) designed for use in servers

* **GeoIP** - use GeoLite2 IP database (local files) to determine country by IP address. Useful for servers.

* **MyRegExpr** - tiny wrapper for RegExpr unit (for easier, but less functional use of regular expressions)

* **TextUtils** - some utilities for string processing (extract plain text from HTML, calculate edit distance between words etc.).

* **Clipboard** - API for clipboard use (at this point only Windows is supported).

* **Database** - class for easy use of databases and it's implementation for MySQL (libmySQL.dll required).

* **Publics** - a system for dynamic access to memory variables. You can publish your variables to make them accessible from scripts or different parts.

* **Translation** - localization system used for runtime strings translation.

### Math

* **Geom2d** - 2D geometry library. Developed in use in real tasks to make its API more convenient.

* **Geom3d** - 3D geometry library.

* **LongMath** - some code for doing math operations on big numbers. Useful for cryptography.

* **RSA** - implementation for RSA cipher algorithm.

* **Crypto** - simple encryption implementations (not secure!).

### Graphics

* **GFXFormats** - import/export of different image formats: TGA, PNG, JPEG, DDS, PVR. Implementation depends on platform, may require external libraries (lodePNG).
Colors - operations on ARGB colors: adjustments, transformation, blending etc.

* **FastGFX** - code library for drawing operations on ARGB or 8bit mono surfaces. Anti-aliased simple primitives, texturing with bilinear filrering.

* **Images** - class definition for RAW image with wide choice of supported pixel formats.

* **UnicodeFont** - library for own raster font format (it supports unicode characters, that's why it is called that)

* **FreeTypeFont** - library for vector fonts (TTF, OTF and others) supported by libFreeType.

* **Filters** - some transformations for ARGB and 8bit-mono images: blur, sharpen, color transform etc.

* **GlyphCaches** - algorithms for dynamic glyph atlases useful for text rendering.

* **Regions** - shape masks, useful for GUI systems.

### Network and Web

* **HttpRequests** - simple cross-platform interface for executing HTTP queries (GET/POST)

* **Network** - wrapper for UDP socket. There were many protocols, but I've removed them all as unused, so only UDP is left. Maybe I'll add something back again.

* **SCGI** - a framework for SCGI server application: build a web site with just a few lines of code. Supports template system where you keep all your HTML in external files.

### Debug

* **StackTrace** - used to generate stack trace text reports, mostly for exception handling

* **Profiling** - embedded sampling profiler (unfinished)

* **MemoryLeakUtils** - some tools for memory leaks tracking (deprecated)

### Platform-specific units

* **Android** - support for Android's native API

* **AndroidMediaPlayer** - wrapper for AndroidMediaPlayer class (used to play media files)

* **AndroidSoundPool** - wrapper for AndroidSoundPool class (used to play short sounds)
