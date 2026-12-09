# API Reference

__RFviewJS__ is a self-contained JavaScript module for RNA secondary structure visualization and editing. It requires no build step and no external dependencies: a single `<script>` tag is enough.


## Installation

To install __RFviewJS__ on your webpage, just obtain `RFview.js` from the [Git repository](https://github.com/dincarnato/rfviewjs) (under `scripts/RFview.js`), upload it to your webserver and include it with a plain `<script>` tag:

```html
<script src="path/to/RFview.js"></script>
```

Alternatively, you can directly import it from the official RFviewJS website:

```html
<script src="https://rfview.incarnatolab.com/scripts/RFview.js"></script>
```

The module exports a single global class, `RFviewJS`. 


## Quick start

```html
<!DOCTYPE html>
<html>
<head>
  <script src="RFview.js"></script>
  <style>
    html, body { height: 100%; margin: 0; }
    #viewer { width: 100%; height: 100%; }
  </style>
</head>
<body>
  <div id="viewer"></div>
  <script>
    const viewer = new RFviewJS(document.getElementById('viewer'));

    viewer.load({
      sequence:  'GGGUCUAUCUAUUGGAGAGAACCAUGGAGAAACCC',
      structure: '((((...(((((.((......)))))))...))))',
    });
  </script>
</body>
</html>
```

Several usage examples are available from the [Git repository](https://github.com/dincarnato/rfviewjs) (under `examples/`).


## Constructor

```js
const viewer = new RFviewJS(container, options);
```

`container` is any DOM element. The viewer fills it completely, so give the element explicit dimensions (usually via CSS).

### Viewer options

| Option | Type | Default | Description |
|---|---|---|---|
| `toolbarPosition` | `'left'` \| `'right'` \| `'top'` \| `'bottom'` | `'left'` | Toolbar's positioning in the canvas |
| `statusBar` | `boolean` | `true` | Shows the bottom status bar containing general information about the structure (sequence length, base-pair count, etc.) |
| `canvasDrop` | `boolean` | `true` | Enables loading of structure/reactivity/annotation files via direct drag-and-drop onto the canvas |
| `layout` | `'auto'` \| `'radiate'` \| `'extradiate'` \| `'naview'` | `'auto'` | RNA secondary structure rendering algorithm. `'radiate'` is the VARNA-style layout with the exterior loop on a straight line. `'extradiate'` (Extended Radiate) keeps every helix of the exterior loop above the line and, where two of them collide, stretches one backbone segment between them until they no longer overlap, drawing that segment thicker (see `--rv-backbone-stretch-width`) and interrupted where other structure passes over it. A helix is mirrored below the line only when stretching alone cannot free it. `'naview'` places loops on circles. `'auto'` counts the helix crossings of each layout and keeps the one with the fewest, trying Extended Radiate first, then Radiate, then NAView, so a later layout is taken only when it has fewer crossings (within tolerance, see `autoLayoutTolerance` below) |
| `extRadiateMirror` | `boolean` | `false` | Lets the Extended Radiate layout mirror helices of the exterior loop below the line (as Radiate does) before stretching, so only what still collides is stretched. Off, every helix stays above the line unless stretching alone cannot free it. Also available as __Allow helix mirroring in Extended Radiate__ in the General tab of the Settings dialog |
| `disableRadiateMirror` | `boolean` | `false` | Keeps every helix of the exterior loop above the line in the Radiate layout, instead of mirroring helices below it when that gives fewer collisions. A helix can still be flipped by dragging it across the line. Also available as __Disable helix mirroring in Radiate__ in the General tab of the Settings dialog |
| `autoLayoutTolerance` | `numeric` | `0` | Number of extra overlapping helix pairs a later layout in the auto order (Radiate, NAView) is allowed before it is preferred over the current best |
| `showIndices` | `boolean` | `true` | Shows position index labels |
| `showColors` | `boolean` | `true` | Shows reactivity colors to bases on load (see `colorMap` below) |
| `showPairAnnotations` | `boolean` | `true` | Shows base-pair/helix-level annotation boxes on load |
| `showInsets` | `boolean` | `true` | Shows inset panels of non-nested interactions for Stockholm structures on load |
| `showLabels` | `boolean` | `true` | Shows labels of SS_cons annotations for Stockholm structures on load |
| `showSsEnds` | `boolean` | `false` | Shows single-stranded (unstructured) nucleotides at either ends of a structure (off by default) |
| `showPseudoknots` | `boolean` | `true` | Shows pseudoknot arcs on load (non-Stockholm structures) |
| `plotGaps` | `boolean` | `false` | For Stockholm alignments, draws every alignment column, including those normally left out because they are mostly gaps (shown as white circles with a grey outline). Consensus statistics and base pairs are unchanged. The setting is read when an alignment is parsed and is shared by all viewers on the page. It can also be set with `RFviewJS.plotGaps = true` before calling `RFviewJS.parseStockholmFile()` |
| `outlineMode` | `boolean` | `false` | Starts in [outline mode](#outline-mode) (backbone only, with colored domains) |
| `outlineDomains` | `array` | — | [Domains](#outline-mode) to define on load, as `{name, start, end, color}` or `{name, ranges, color}` objects. At the top level they apply to every structure, and a structure entry can carry its own list instead |
| `weighting` | `boolean` | `true` | Starts with sequence weighting of the consensus on (R2R GSC weights up to 1000 sequences, position-based weights above) or off (plain frequencies). Stockholm alignments only, it can also be given to `load()` |
| `theme` | `string` | — | Name of a theme to apply, e.g. `'dark'`: the class `rv-theme-<name>` is added to the viewer root, so the matching stylesheet from the `css/` folder must be loaded (see [Themes](#themes)) |
| `showPercCanonical` | `boolean` | `false` | Activates % canonical pairs coloring on load for Stockholm alignments (colors every base-pair by the percentage of sequences in the alignment that form a canonical pair [AU, GC or GU] at that position). It has no effect on non-Stockholm structures. |
| `autoRefit` | `boolean` | `true` | Automatically refits structure to the canvas upon helix rotation |
| `transitionDuration` | `numeric` | `600` | Duration (in ms) of the transition when switching between alternative structures that share the same sequence |
| `buttons` | `object` \| `false` | all on | Fine-grained toolbar control (see [Toolbar buttonw](#toolbar-buttons) below) |
| `width` | `numeric` \| `string` | — | Width of the container (e.g. `800` or `'100%'`) |
| `height` | `numeric` \| `string` | — | Height of the container |
| `id` | `string` | — | Used as the basename when saving the structure as SVG |
| `colorMap` | `object` | — | A [colorMap object](#color-maps) used as the default for the initial `load()` call triggered by the constructor (__Note:__ it has no effect on subsequent `load()` calls) |
| `relaxedSequence` | `boolean` | `false` | Disables sequence character validation, allowing any character (custom alphabets) to be used. When enabled, all base pairs are rendered as single lines regardless of the base identity |
| `nucleotideColors` | `boolean` \| `object` | `false` | Colors every base by its nucleotide instead of by reactivity. `true` uses the defaults (A `#e15759`, C `#4e79a7`, G `#f28e2b`, U `#59a14f`), an object such as `{ A: '#ff0000', G: '#0000ff' }` overrides any of them. Also available as the __Color by nucleotide__ toggle in the Appearance tab of the Settings dialog |

The constructor always calls `load(options)` at the end, so any key accepted by `load()` can be passed directly to the constructor.


### Toolbar buttons

The module allows full toolbar customization. Toggling of individual buttons can be controlled as it follows:

```js
const viewer = new RFviewJS(container, {
  buttons: {
    upload:          true,   // Structure/Reactivity/Annotation file upload
    rfam:            true,   // Fetch alignment from Rfam
    manualInput:     true,   // Manual input of sequence & structure
    cleanOne:        true,   // Clear current structure
    cleanAll:        true,   // Clear all structures
    zoomIn:          true,   // Zoom in
    zoomOut:         true,   // Zoom out
    fit:             true,   // Fit structure to canvas
    autoRefit:       true,   // Automatically refits structure to canvas upon helix rotation
    reset:           true,   // Layout reset
    save:            true,   // SVG export
    indices:         true,   // Toggle display position indices
    colorMap:        true,   // Toggle display reactivities
    pairAnnotations: true,   // Toggle display base-pair/helix-level annotations
    pseudoknots:     true,   // Toggle display pseudoknots
    insets:          true,   // Toggle display of inset panels (Stockholm structures)
    labels:          true,   // Toggle display of labels from SS_cons annotation lines (Stockholm structures)
    ssEnds:          true,   // Toggle display single-stranded bases at either ends of a structure (when present)
    weighting:       true,   // Toggle sequence weighting of the consensus (Stockholm structures)
    percCanonical:   true,   // Toggle display % canonical pairs coloring (Stockholm structures)
    alignment:       true,   // Switch to the alignment view (Stockholm structures)
    outline:         true,   // Toggle outline mode
    layout:          true,   // Structure rendering layout switching
    toolbarPos:      true,   // Toolbar repositioning
  }
});
```

Omitted keys default to `true`. Setting `buttons: false` is equivalent to setting every key to `false`. Please note, __the Settings and About buttons cannot be hidden__.


## Public methods

| Method | Argument(s) | Description |
|---|---|---|
| `fit()` | | Fits the current structure to the canvas, with a small padding. Called automatically after every `load()` |
| `reset()` | | Redraws the current structure from scratch (discards any manual helix rotations) |
| `clear()` | | Removes all structures and annotations and resets the viewer to a blank state |
| `toggleLayout()` | | Cycles the rendering layout through Radiate, Extended Radiate and NAView, preserving all annotations and canon state |
| `clearCurrent()` | | Removes only the currently active structure. The remaining structures stay loaded and the viewer switches to the next one. Falls back to `clear()` if only one structure is loaded |
| `moveStructure()` | `from`, `to` | Moves the structure at 0-based index `from` to index `to`, as dragging its tab does. The shown structure stays the same, and the new order is used by Reset layout and by later index-based calls |
| `getStructureOrder()` | | Returns the labels of the loaded structures in their current order |
| `switchToStructure()` | `index` \| `label` | Switches to another structure. Structures can be specified via their 0-based index (which follows the current order of the tabs) or by label string. If sequences match, therefore structures represent alternative conformations of the same RNA, a smooth animated transition is triggered |
| `setShowIndices()` | `bool` | Shows or hides position index labels |
| `setShowColors()` | `bool` | Toggles reactivity coloring |
| `setShowPairAnnotations()` | `bool` | Toggles base-pair/helix-level annotation boxes |
| `setShowInsets()` | `bool` | Toggles inset panels for non-nested interactions (Stockholm structures) |
| `setShowLabels()` | `bool` | Toggles labels for SS_cons annotation lines (Stockholm structures) |
| `setShowSsEnds()` | `bool` | Toggles rendering of single-stranded nucleotides at either ends of a structure |
| `setWeighting()` | `bool` | Turns sequence weighting of the consensus on or off (Stockholm structures) |
| `getWeighting()` | | Returns whether sequence weighting is on |
| `setLayoutAlgorithm()` | `algorithm` | Switches the RNA structure rendering algorithm (`'auto'`, `'radiate'`, `'extradiate'` or `'naview'`) and re-renders |
| `fetchRfam()` | `id` | Fetches a Stockholm alignment from Rfam by family ID (e.g., `'RF00162'`) and loads it. Returns a promise |
| `exportSVGString()` | | Renders the current structure and returns it as an SVG string. Useful for programmatic export without triggering a file-save dialog. In outline mode, the outline (backbone, domains and legend) is exported instead |
| `setOutlineMode()` | `bool` | Turns [outline mode](#outline-mode) on or off |
| `getOutlineMode()` | | Returns whether outline mode is on |
| `addOutlineDomain()` | `domain` | Adds a [domain](#outline-mode) to the current structure. Missing keys get defaults, and positions are clamped to the RNA. Returns the stored domain |
| `removeOutlineDomain()` | `index` | Removes the domain at the given 0-based index |
| `addOutlineRange()` | `index`, `start`, `end` | Adds a range to the domain at the given 0-based index. Without `start` and `end`, the range runs from the base after the domain's last range to the end of the RNA |
| `removeOutlineRange()` | `index`, `rangeIndex` | Removes one range of a domain (0-based indices). A domain keeps at least one range |
| `getOutlineDomains()` | | Returns a copy of the current structure's domains |
| `setOutlineDomains()` | `array` | Replaces the current structure's domains |
| `clearOutlineDomains()` | | Removes all domains of the current structure |
| `destroy()` | | Removes the viewer from the page and releases its listeners and observers |


### load()

`load(config)` is the main method. Every key is optional unless stated otherwise.

#### Loading single structures

```js
viewer.load({
  sequence:  'GGGGAUUCCCC',    // Required (Ts are auto-converted to Us)
  structure: '((((...))))',    // Required
  label:     'RNA#1',          // Structure ID/label

  values:     [...],           // Array of per-base reactivities
  showColors: true,            // Whether to apply reactivity coloring on load()
  colorMap:   { ... },         // see "Color maps" section below (can be omitted for default reactivity coloring)
  nanColor:  '#999999',        // Color of bases with NaN values

  pairAnnotations:  [...],     // see "Base-pair annotations" section below
  pairAnnotColorMap: { ... },  // Color map for base-pair annotation boxes
  pairProbabilities: ...,      // see "Base-pairing probabilities" section below
  pairProbColorMap:  { ... },  // Color scale for base-pairing probabilities
  
  helixAnnotations:  [...],    // see "Helix-level annotations"

  outlineDomains:    [...],    // see "Outline mode" section below
});
```

`structure` accepts standard dot-bracket notation. Square brackets `[]`, curly braces `{}`, and angle brackets `<>`, as well as upper-case/lower-case pairs (e.g., `Aa`) are also accepted.

`values` must have the same length as `sequence`. `NaN` can be used for positions with no data, which will be colored by `nanColor`.


#### Multiple structures in one canvas

Multiple structures can be simultaneously loaded by passing a `structures` array. Each entry is a structure-level config object. Keys declared at the top level act as shared defaults, and each structure entry can override them individually.

```js
viewer.load({
  sequence:   'GGGAAAUUUCCC',    // Shared sequence
  showColors: true,              // Shared color map display flag
  structures: [
    {
      label:     'Structure 1 — Default reactivity colorMap',
      structure: '(((......)))',
      values:    [ ... ],
      // no colorMap defined, falls back to built-in default
    },
    {
      label:     'Structure 2 — Custom colorMap',
      structure: '(((...)))...',
      values:    [ ... ],
      colorMap:  { ... },
      nanColor:  '#999999',
    },
  ],
});
```

The viewer will automatically display a structure switcher when more than one structure is loaded. Switching between structures with the same sequence triggers a smooth animated transition.

Each entry in `structures` can contain: `label`, `sequence`, `structure`, `values`, `colorMap`, `pairAnnotations`, `pairAnnotColorMap`, `helixAnnotations`, `pairProbabilities` and `pairProbColorMap`.


#### Loading from text: dot-bracket, CT and Stockholm

Raw dot-bracket, CT and Stockholm file contents can be directly passed as `fileText` (or the Stockholm-specific alias `stockholmText`) to the constructor, or to the `load()` method. The format is auto-detected.

```js
// Stockholm alignment
viewer.load({ stockholmText: stockholmFileText, label: 'RF00162' });

// Dot-bracket / CT
viewer.load({ fileText: structureFileText });
```

When `label` is provided, it overrides the name extracted from the file (e.g., `#=GF AC` or `#=GF ID` for Stockholm files). If the file contains multiple records, the label is suffixed with `(1)`, `(2)`, and so on.

Stockholm files are parsed into an R2R-style consensus structure, computed from every sequence in the file (GSC sequence weights for up to 1,000 sequences, position-based weights above). Columns with fewer than 25% residues are removed, as R-scape does before calling R2R, and position labels keep the original alignment column numbers, so that covariation data loaded afterwards aligns correctly. The alignment view shows the first 1,000 sequences. For additional details, please see __[Visualization of structures from Stockholm alignments](https://rfviewjs-docs.readthedocs.io/en/latest/interfaces/#visualization-of-structures-from-stockholm-alignments)__.

Furthermore, any additional `#=GC SS_cons_*` entry in the file is processed and labeled on the consensus structure. Non-nested interactions (such as pseudoknots, cross-covariations, etc.) are displayed as separate insets and labeled. Hovering on the inset causes the corresponding bases in the consensus structure to glow up.


#### Fetching from Rfam

Alignments can also be directly fetched from __[Rfam](https://rfam.org/)__, by passing an Rfam ID to `rfamId` directly to the constructor, or to the `load()` method:

```js
viewer.load({ rfamId: 'RF00162' });
```

Alternatively, alignments can be fetched via the `fetchRfam()` method after construction:

```js
viewer.fetchRfam('RF00162');
```


#### Multiple Stockholm alignments in one canvas

To load multiple Stockholm files into the same canvas as switchable structures, use `RFviewJS.parseStockholmFile()` to pre-parse each file into the structures array format, then spread them into a single `structures` array:

```js
viewer.load({
  structures: [
    ...RFviewJS.parseStockholmFile(stockholmText1, 'RF00162'),
    ...RFviewJS.parseStockholmFile(stockholmText2, 'RF00504'),
  ],
});
```

After loading, covariation data for each alignment must be applied while that structure is active (see [`switchToStructure()`](#public-methods) and [`loadCov()`](#loadcov)):

```js
viewer.switchToStructure(1);      // Switches to structure RF00504
viewer.loadCov(covFileText);      // Loads base-pair covariation data from R-scape's .cov file text
viewer.loadCov(helixCovFileText); // Loads helix-level covariation data from R-scape's .helixcov file text
```


## Outline mode

Outline mode reduces the structure to its backbone, drawn as a single thick line, over which colored __domains__ can be highlighted (see [the interface description](https://rfviewjs-docs.readthedocs.io/en/latest/interfaces/#outline-mode)). A domain covers one range of bases or several disconnected ones (e.g. 34-50 and 90-105), drawn in the same color under a single legend entry. Domains belong to the structure they were defined on, so each structure in a multi-structure viewer keeps its own set, and they survive toggling the mode, re-layouts and the SS ends toggle.

Domains can be given in the config, at the top level (shared by every structure) or inside a `structures` entry (that structure only), with the same keys and defaults as below:

```js
const viewer = new RFviewJS(el, {
  stockholmText: text,
  outlineMode: true,
  outlineDomains: [
    { name: 'P1', start: 1,  end: 60,  color: '#e6194b' },
    { name: 'P2', start: 61, end: 140, color: '#4363d8' },
    { name: 'P3', ranges: [[141, 160], [220, 245]], color: '#3cb44b' },   // two disconnected ranges
  ],
});
```

Or from the API, after loading:

```js
viewer.setOutlineMode(true);

viewer.setOutlineDomains([
  { name: "5' domain", start: 1,   end: 120, color: '#e6194b' },
  { name: 'PK region', start: 121, end: 260, color: '#4363d8' },
]);
viewer.addOutlineDomain({ start: 300, end: 9999 });   // "Domain #3", black, end clamped to the last base
viewer.addOutlineRange(0, 400, 420);                  // "5' domain" now also covers bases 400-420

const domains = viewer.getOutlineDomains();           // [{name, ranges, start, end, color}, ...]
const svg = viewer.exportSVGString();                 // outline + domains + legend
```

Each domain is an object:

| Key | Type | Default | Description |
|---|---|---|---|
| `name` | `string` | `Domain #k` | Shown in the legend |
| `start` | `numeric` | end of the previous domain + 1 (or the first base) | First base of the domain, inclusive |
| `end` | `numeric` | last base | Last base of the domain, inclusive |
| `ranges` | `array` | — | Several ranges for the same domain, as `[start, end]` pairs or `{start, end}` objects (e.g. `[[34, 50], [90, 105]]`). When given, `start` and `end` are ignored |
| `color` | `string` | `#000000` | Hex color |

__Note:__ unlike `pairAnnotations`, `start` and `end` are __1-based__ and follow the numbering shown by the index labels: base numbers for plain structures, original alignment column numbers for structures loaded from Stockholm alignments. Values outside the RNA are clamped, and `start` &gt; `end` is swapped. `getOutlineDomains()` always returns `ranges`, together with `start` and `end` of the first range. The line color and thickness are controlled by the `--rv-outline-color` and `--rv-outline-width` [CSS custom properties](#outline-mode_1).


## Color maps

A color map controls how `values` are mapped to base colors. If no `colorMap` is provided, coloring falls back to the built-in reactivity discrete color map:

| Value range | Color | 
|-------------|-------|
| 0-0.3 | `#1f2328` (black) |
| 0.3-0.7 | `#f5c518` (yellow) |
| 0.7+ | `#cc0000` (red) |
| NaN | `#808080` (grey) |


### Shorthand gradient

As a quick shortcut, a two-stop gradient can be created without writing a full colorMap object:

```js
viewer.load({
  sequence:         '...', 
  structure:        '...', 
  values:           [ ... ],
  colorMapMin:      0,          // Minimum value (default: 0)
  colorMapMax:      1,          // Maximum value (default: 1)
  colorMapMinColor: '#4870c8',  // colorMapMin color
  colorMapMaxColor: '#bd0530',  // colorMapMax color
  colorMapNaN:      '#808080',  // Color for NaN positions
});
```


### Full colormap object

For complete control, a full `colorMap` object can be created:

```js
const COLOR_MAP = {
  type:     'discrete',   // 'discrete' or 'gradient'
  min:      0,            // Lower bound for the first stop (gradient only)
  nanColor: '#999999',    // Color for NaN / missing values

  stops: [
    { value: 0.3, color: '#1e3a55' },   // Upper bound of the first stop
    { value: 0.7, color: '#60a5fa' },
    { value: 1.0, color: '#9353ea' },
  ],
};

viewer.load({
  sequence:   '...', 
  structure:  '...', 
  values:     [ ... ],
  showColors: true,
  colorMap:   COLOR_MAP,
});
```

With `type: 'discrete'`, each stop defines the upper bound of a color band. Any value &le; `stops[0].value` will get `stops[0].color`, while values beyond the last stop get the last stop's color.

With `type: 'gradient'`, colors are interpolated linearly between stops. Values below the first stop or above the last stop are clamped.

Stops are sorted by `value` automatically.


## Base-pair annotations

`pairAnnotations` are drawn as colored boxes surrounding specific base-pairs, and they are useful for highlighting, for example, significantly covarying pairs.

Each annotation is an object:

```js
viewer.load({
  sequence, structure,
  pairAnnotations: [
    { i: 5,  color: '#e74c3c' },             // Annotates pair at position 5
    { i: 12, j: 40, color: '#3498db', opacity: 0.5 },
    { i: 20, value: 0.8 },                   // Colored via pairAnnotColorMap
  ],
  pairAnnotColorMap: {
    type: 'gradient',
    stops: [
      { value: 0.0, color: '#ffffff' },
      { value: 1.0, color: '#e74c3c' },
    ],
  },
});
```

where:

| Key | Type | Default | Description |
|---|---|---|---|
| `i` | `numeric` | | 0-indexed position of the first base of the pair (required) |
| `j` | `numeric` | `pairs[i]` | 0-indexed position of the second base of the pair (optional). Defaults to the pair partner of `i` in the current structure |
| `color` | `string` | | Hex color (__Note:__`color` and `value` are mutually exclusive) |
| `value` | `numeric` | | Mapped to a color through `pairAnnotColorMap` (__Note:__`color` and `value` are mutually exclusive) |
| `opacity` | `numeric` | `0.5` | Fill opacity |
| `strokeWidth` | `numeric` | `1.5` | Border thickness |
| `padding` | `numeric` | `5` | Extra padding around the base-pair in scene units |

`i` and `j` must refer to an actual base pair in the structure. The viewer validates annotations at load time and reports any that reference unpaired or out-of-range positions.

__Note:__ when annotating structures loaded from Stockholm alignments, `i` and `j` refer to the original alignment column (0-based), not the rendered position. The viewer remaps it automatically.


## Base-pairing probabilities

Base-pairing probabilities color the bond of every base pair of a structure (pseudoknot arcs included). They are only supported for structures, not for Stockholm alignments. They can be given in the config, either as the text of a dot-plot (`.dp`) file (see [File formats](https://rfviewjs-docs.readthedocs.io/en/latest/file-formats/)) or as an array of `{i, j, prob}` objects, at the top level or inside a `structures` entry:

```js
const viewer = new RFviewJS(el, {
  fileText: rdatFileText,          // or sequence + structure, or a dot-bracket / CT file
  pairProbabilities: dpFileText,   // or [{ i: 3, j: 459, prob: 0.99 }, ...]
});
```

| Key | Type | Description |
|---|---|---|
| `i`, `j` | `numeric` | __0-based__ positions of the two bases |
| `prob` | `numeric` | Pairing probability, between 0 and 1 |

Pairs that are not part of the structure are ignored, and base pairs without a probability keep the default bond color. The color scale is a [color map](#color-maps) whose values are probabilities between 0 and 1. It can be continuous (`gradient`) or `discrete`, and defaults to:

```js
pairProbColorMap: {
  type: 'discrete',
  stops: [
    { value: 0.1, color: '#979797' },   // <10%
    { value: 0.4, color: '#ffcc07' },   // 10-40%
    { value: 0.7, color: '#478ecc' },   // 40-70%
    { value: 1.0, color: '#58b14a' },   // 70-100%
  ],
}
```

Probabilities can also be added after loading with [`loadPairProbabilities()`](#loadpairprobabilities). They are shown and hidden by the pair annotations toggle (`showPairAnnotations`, `setShowPairAnnotations()`), and a legend is added to the canvas and to the exported SVG.


## Helix-level annotations

`helixAnnotations` are drawn as colored bounding boxes around entire helices, and they are useful for highlighting, for example, significantly covarying helices.

Each annotation is an object with `i` specifying any paired position within the target helix. The viewer automatically walks outward to find the outermost pair of the helix, then inward to collect all stacked pairs, so the box encompasses the full helix regardless of which position `i` points to.

```js
viewer.load({
  sequence, structure,
  helixAnnotations: [
    { i: 5,  color: '#e74c3c' },
    { i: 20, color: '#3498db', opacity: 0.12, strokeWidth: 2 },
    { i: 40, padding: 30 },
  ],
});
```

where:

| Key | Type | Default | Description |
|---|---|---|---|
| `i` | `numeric` | | 0-indexed position of any base within the target helix (required). Must be a paired position |
| `color` | `string` | `--rv-helix-annot-color` | Hex color of the annotation box. Falls back to the CSS custom property `--rv-helix-annot-color` |
| `opacity` | `numeric` | `0.5` | Fill opacity |
| `strokeWidth` | `numeric` | `1.5` | Border thickness |
| `padding` | `numeric` | `--rv-helix-annot-padding` | Extra padding around the helix in scene units. Falls back to the CSS custom property `--rv-helix-annot-padding` |

__Note #1:__ `helixAnnotations` does not support `value`/`helixAnnotColorMap`. Use `color` directly for per-annotation coloring.

__Note #2:__ when annotating structures loaded from Stockholm alignments, `i` refers to the original alignment column (0-based), not the rendered position. The viewer remaps it automatically.


## Post-load annotation methods

### loadCov()

Loads __[R-scape](https://github.com/EddyRivasLab/R-scape)__'s covariation files (`.cov` or `.helixcov` format), or TSV files (please see __[File formats](https://rfviewjs-docs.readthedocs.io/en/latest/file-formats/#base-pair-helix-level-annotations)__ for more information) onto the currently displayed structure. The method auto-detects the format.

```js
try {
  viewer.loadCov(covFileText);
} catch (e) {
  console.warn('Covariation error:', e.message);
}
```

Base-pair annotations from a `.cov` file are color-coded by E-value, while TSV annotations are colored by group ID (third field). A `.helixcov` file draws a bounding box around each significantly covarying helix.

`loadCov()` throws an exception if the file contains pairs that cannot be mapped onto the current structure (e.g. if the structure was not yet loaded, or if the file belongs to a different alignment). Exceptions can be caught via wrapping in `try/catch`.

When working with multiple structures, `switchToStructure()` can be called first to select the correct target structure before calling `loadCov()`:

```js
viewer.switchToStructure(0);
viewer.loadCov(cov1);

viewer.switchToStructure(1);
viewer.loadCov(cov2);

viewer.switchToStructure(0);   // Goes back to the first structure
```


### loadPairProbabilities()

Loads base-pairing probabilities onto the current structure and colors the bond of every base pair accordingly (see [Base-pairing probabilities](#base-pairing-probabilities)). It takes either the text of a dot-plot (`.dp`) file, or an array of `{i, j, prob}` objects (__0-based__ positions, `prob` between 0 and 1):

```js
viewer.loadPairProbabilities(dpFileText);
viewer.loadPairProbabilities([{ i: 3, j: 459, prob: 0.99 }, { i: 16, j: 287, prob: 0.15 }]);
```

It throws an exception if no structure is loaded, if the current structure comes from a Stockholm alignment, if a pair lies beyond the end of the structure, or if none of the pairs is part of the structure. `clearPairProbabilities()` removes the probabilities again, and `setPairProbColorMap(colorMap)` changes the color scale of the current structure.


### loadHelixCov()

Loads a `.helixcov` file directly (bypassing the auto-detect in `loadCov()`). Only significant helices are drawn. Behaviour and error handling are identical to those of `loadCov()`.

```js
viewer.loadHelixCov(helixCovText);
```


## Static methods

| Method | Description |
|--------|-------------|
| `RFviewJS.parseStockholmFile(text, labelFallback)` | Parses a Stockholm alignment and returns an array of structure-record objects suitable for spreading into a `structures` array (the label is taken from `#=GF ID` or `#=GF AC`, falling back to `labelFallback`) |
| `RFviewJS.parseStockholmFileChunked(file, labelFallback, feedLines, useAllSeqs, onProgress)` | Streaming variant of `parseStockholmFile()` for files too large to hold in memory: `feedLines(file, onLine)` is an async function that reads the input and calls `onLine(line)` for every line. Every sequence contributes to the consensus. With `useAllSeqs`, every sequence (instead of the first 1,000) is also kept for the alignment view. Returns a promise |
| `RFviewJS.parseDbFile(text, label)` | Parses a dot-bracket, CT or RDAT file (or a Stockholm alignment) and returns an array of structure records |
| `RFviewJS.parseCTFile(text)` | Parses a CT file and returns structure records |
| `RFviewJS.parseRdatFile(text)` | Parses an RDAT file and returns structure records (with `values` when the file holds reactivities) |
| `RFviewJS.parseDpFile(text)` | Parses a dot-plot (`.dp`) file and returns an array of `{i, j, prob}` objects (0-based positions) |
| `RFviewJS.parseXmlReactivity(text)` | Parses an RNA Framework XML reactivity file |
| `RFviewJS.parsePairAnnotFile(text)` | Parses a TSV pair-annotation file |
| `RFviewJS.parseCovFile(text)` | Parses an R-scape `.cov` file |
| `RFviewJS.parseHelixCovFile(text)` | Parses an R-scape `.helixcov` file |
| `RFviewJS.buildAnnotColorMap(pairs)` | Builds a color map for a set of pair annotations |


## CSS custom properties

All visual properties are exposed as CSS custom properties set on the `.rv` root element, so any theme can be applied from a stylesheet without touching the JS.


### Color palette

| Property | Default | Description |
|---|---|---|
| `--rv-bg` | `#ffffff` | Canvas and toolbar background |
| `--rv-surface` | `#f6f8fa` | Panel and dialog background |
| `--rv-border` | `#d0d7de` | Border color for panels and controls |
| `--rv-text` | `#1f2328` | Primary text color |
| `--rv-muted` | `#656d76` | Secondary / label text color |
| `--rv-accent` | `#0969da` | Buttons, links, and highlights |
| `--rv-accent2` | `#2da44e` | Secondary accent (green), used for pair formation highlights |
| `--rv-accent3` | `#8250df` | Tertiary accent (purple) |
| `--rv-error-border` | — | Border color for error states |
| `--rv-error` | `#cf222e` | Error messages |
| `--rv-logo-filter` | `none` | CSS filter applied to the RFview logo in the About dialog (`invert(1)` for dark themes) |


### Structure drawing

| Property | Default | Description |
|---|---|---|
| `--rv-backbone` | `#1f2328` | Backbone line color |
| `--rv-backbone-width` | `2` | Backbone stroke width |
| `--rv-backbone-stretch-width` | `6` | Stroke width of the backbone segments stretched by the Extended Radiate layout |
| `--rv-basepair` | `#1f2328` | Base-pair line color |
| `--rv-basepair-width` | `2.2` | Base-pair stroke width |
| `--rv-pseudopair` | `#0969da` | Pseudoknot color |
| `--rv-pseudopair-width` | `2` | Pseudoknot stroke width |
| `--rv-base-fill` | `#eaeef2` | Default (no-data) base circle fill |
| `--rv-base-stroke` | `#1f2328` | Base circle border color |
| `--rv-base-stroke-width` | `2` | Base circle border width |
| `--rv-base-hover` | `#bbd4f0` | Base fill on hover |
| `--rv-base-radius` | `11` | Base circle radius in SVG units |
| `--rv-base-label-color` | `#1f2328` | Nucleotide letter color |
| `--rv-base-label-font` | `monospace` | Nucleotide letter font |
| `--rv-base-label-font-size` | `13` | Nucleotide letter size in px |
| `--rv-base-index-color` | `#656d76` | Position index label color |
| `--rv-base-index-font` | `monospace` | Font family for position index labels |
| `--rv-base-index-font-size` | `12` | Position index label size in px |
| `--rv-base-index-offset` | `26` | Distance from base centre to index label |
| `--rv-noncanon-dot-r` | `4.5` | Radius of the dot drawn for non-canonical base pairs |
| `--rv-noncanon-dot` | `--rv-basepair` | Color of the dot drawn for non-canonical base pairs |
| `--rv-annot-label-font-size` | `12` | Font size of the labels of `SS_cons_*` annotations (Stockholm structures) |
| `--rv-pair-break` | `#ef4444` | Color of base-pairs lost between start and end structure (sharing same sequence) during the animated structure transition |
| `--rv-pair-form` | `#22c55e` | Color of base-pairs gained between start and end structure (sharing same sequence) during the animated structure transition |
| `--rv-rot-line` | `#0969da80` | Color of the rotation axis line shown during helix rotation |
| `--rv-rot-ring` | `#0969da20` | Color of the rotation handle ring shown during helix rotation |


### Insets for non-nested interactions

| Property | Default | Description |
|---|---|---|
| `--rv-inset-max-width` | `120px` | Maximum width of inset panels (automatically set to 1/15th of the canvas width at render time, overriding this default) |
| `--rv-inset-min-width` | `80px` | Minimum width of inset panels |
| `--rv-inset-hover-glow` | `8px` | Glow radius of bases in the main structure when hovering over an inset panel |


### Base-pair annotations

| Property | Default | Description |
|---|---|---|
| `--rv-pair-annot-opacity` | `0.5` | Default fill opacity for annotation boxes |
| `--rv-pair-annot-stroke-width` | `1.5` | Default border width for annotation boxes |
| `--rv-pair-annot-padding` | `16` | Default padding around pairs in scene units |
| `--rv-helix-annot-opacity` | `0.5` | Default fill opacity for helix-level annotation boxes |
| `--rv-helix-annot-padding` | `25` | Padding for helix-level annotation boxes |
| `--rv-helix-annot-color` | `#aff0a8` | Helix-level annotation box color |


### Outline mode

| Property | Default | Description |
|---|---|---|
| `--rv-outline-color` | `#000000` | Color of the backbone line in outline mode (themes set it to their text color) |
| `--rv-outline-width` | `25` | Thickness of the backbone line and of the domains in outline mode, in SVG units (also adjustable from the Settings dialog) |


### Themes

Fourteen ready-made themes are available from the [Git repository](https://github.com/dincarnato/rfviewjs) (under `css/`): `light`, `dark`, `contrast`, `catppuccin`, `dracula`, `forest`, `midnight`, `nord`, `ocean`, `rosepine`, `solarized-dark`, `solarized-light`, `warm`, and `grey`. Each stylesheet is scoped to the class `rv-theme-<name>`, which can be added to the viewer either through the `theme` constructor option or by hand (`rv-grey.css` is the exception: it applies to every viewer on the page). Load the stylesheet after `RFview.js`:

```html
<script src="RFview.js"></script>
<link rel="stylesheet" href="css/rv-dark.css">
<script>
  const viewer = new RFviewJS(document.getElementById('viewer'), { theme: 'dark' });
</script>
```


## Examples

### Single structure with reactivity

```js
const viewer = new RFviewJS(document.getElementById('viewer'), {
  showIndices:     true,
  toolbarPosition: 'left',
  statusBar:       true,
  canvasDrop:      false,
  buttons: {
    upload: false, cleanOne: false, cleanAll: false,
    zoomIn: true, zoomOut: true, fit: true, reset: true, save: true,
    indices: false, colorMap: false, toolbarPos: false,
  },
});

viewer.load({
  sequence:  'GGGUCUAACCC',
  structure: '((((...))))',
  values:    [0.05, 0.82, 0.77, ...],
  showColors: true,
  // colorMap omitted → uses built-in SHAPE default
});
```

### Two alternative folds, same sequence, different colormaps

```js
viewer.load({
  sequence:   SEQ,
  showColors: true,
  structures: [
    {
      label:     'MFE structure',
      structure: STR1,
      values:    VALUES,
      // SHAPE default colormap
    },
    {
      label:     'Alternative fold',
      structure: STR2,
      values:    VALUES,
      colorMap: {
        type: 'discrete', min: 0, nanColor: '#999',
        stops: [
          { value: 0.3, color: '#1e3a55' },
          { value: 0.7, color: '#60a5fa' },
          { value: 1.0, color: '#9353ea' },
        ],
      },
    },
  ],
});
```

### Stockholm alignment with covariation

```js
const viewer = new RFviewJS(el, { statusBar: true });

// Load alignment — label overrides #=GF ID if provided
viewer.load({ stockholmText: stoText, label: 'RF00162' });

// Add R-scape covariation (pair-level)
try { viewer.loadCov(covText); } catch (e) { console.warn(e.message); }

// Add R-scape helix covariation (helix-level boxes)
try { viewer.loadCov(helixCovText); } catch (e) { console.warn(e.message); }
```

### Two Stockholm alignments with covariation each

```js
viewer.load({
  structures: [
    ...RFviewJS.parseStockholmFile(sto1, 'RF00162'),
    ...RFviewJS.parseStockholmFile(sto2, 'RF00504'),
  ],
});

// Apply covariation to the first alignment
viewer.switchToStructure(0);
try { viewer.loadCov(cov1); } catch (e) { console.warn(e.message); }
try { viewer.loadCov(helixCov1); } catch (e) { console.warn(e.message); }

// Apply covariation to the second alignment
viewer.switchToStructure(1);
try { viewer.loadCov(cov2); } catch (e) { console.warn(e.message); }
try { viewer.loadCov(helixCov2); } catch (e) { console.warn(e.message); }

// Start on the first
viewer.switchToStructure(0);
```

### Programmatic control

```js
// Toggle features
viewer.setShowColors(false);
viewer.setShowIndices(false);
viewer.setShowPairAnnotations(true);

// Switch layout algorithm
viewer.setLayoutAlgorithm('naview');

// Navigate structures
viewer.switchToStructure(0);
viewer.switchToStructure('Alternative fold');

// Zoom / reset
viewer.fit();
viewer.reset();

// Tear down
viewer.clear();
```
