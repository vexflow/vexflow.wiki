| VexFlow 5 | VexFlow 4 | Comments |
| ----------- | ----------- | ----------- |
| ✅ Load any SMuFL font at runtime (otf / woff / woff2). | Font paths are bundled into the library. | The V5 approach allows developers to use new SMuFL fonts without requiring VexFlow maintainers to extract the paths from the font and build a font-specific VexFlow. |
| ✅ Methods and properties are camelCase as much as possible. | There is a mix of snake_case and camelCase. | Obviously this is a large breaking change, but favoring camelCase makes it easier to onboard new JS/TS developers. |
| ❌ Since we now require SMuFL fonts to be loaded (via FontFace API or node canvas's registerFont()), some environments may no longer work. It is possible that we broke apps that use jsdom for rendering. | B | C |
| ❌ SVGs include the unicode of each music symbol. As a result, if the resulting SVG file is downloaded and sent to a user without the required SMuFL fonts installed, they will see empty squares □. | SVGs include all paths of every music symbol. | C |
| ✅ SVG scores are slim and trim, since they only include one unicode characters for each music symbol, and also a font-family declaration. | ❌ Since SVG scores included all path data for each musical symbol, the SVGs can become very large with lots of points & curves. | There is a possible performance improvement for very large scores. We still need to measure this. |
| A | B | C |
| A | B | C |
| A | B | C |
| A | B | C |
