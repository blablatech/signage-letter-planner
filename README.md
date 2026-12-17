# Signage Letter Planner

A measurement and layout guide for sign makers, channel-letter artwork and fabrication discussions. Enter real measured bounding boxes rather than relying on a font approximation.

## Use it
1. Download the repository and open `index.html` in a modern browser.
2. Enter overall sign width, letter height, left/right margin and word/group spacing in centimetres.
3. Enter each letter or combined group as `label, width`. One blank line separates word groups.
4. Choose **Fit available width** to calculate uniform inter-letter gaps, or **Fixed, centred** to centre the specified spacing inside the usable region.
5. Download an editable SVG measurement guide or CSV position list. Open the SVG in a vector editor and use the CSV as a placement reference.

For example:

```text
FOOD, 88

'N, 32

TREES, 118
```

Each combined group has one bounding-box width. Use individual letters when you want the tool to calculate letter-to-letter gaps as well.

## How it works
The available region is overall width minus both margins. Word gaps are fixed; the remaining width after subtracting measured boxes and word gaps is allocated to uniform letter gaps, or to centring spare space in fixed-spacing mode. For inputs with no intra-group gaps, any spare space is centred. Overfull layouts are rejected. Output positions are measured horizontally from the left edge of the sign.

## Limitations
This is a measurement guide, not an optical kerning engine or CAD/CAM fabrication file. Boxes in the SVG are not final letter geometry; use actual vector outlines, confirm manufacturing tolerances, fixing points, visual kerning, structural and electrical requirements separately. The height is uniform in this version. SVG physical dimensions are in millimetres; CSV measurements are centimetres.

## Version 0.2.0

Added a centreline coordinate measured from the left sign edge for each letter or group, in both the layout table and CSV. The existing CSV columns retain their order, with the new centreline column appended. Use centrelines as placement references, not as drilling or fixing instructions.


## Tests
Run `node test.js` (Node 18+). Tests cover automatic and fixed spacing, group parsing, single item centring, overflow, SVG escaping and CSV quoting. The actual browser UI and printed SVG guide should be checked manually before fabrication.

Browser and device-specific checks remain manual.

## Contributing
Please open an issue describing measurements, expected gaps and the actual result. Include regression tests in pull requests and avoid sharing private customer artwork.

## License
MIT — see LICENSE.
