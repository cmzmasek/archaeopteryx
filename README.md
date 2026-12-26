# Archaeopteryx

**The desktop viewer for phylogenetic figures worth publishing.**

Archaeopteryx is an offline application for visualizing, annotating and analyzing
phylogenetic trees, built for publication-quality figures. It reads phyloXML,
Newick / New Hampshire (NH/NHX) and Nexus — including annotated
[**BEAST / BEAST X** output](#beast-and-beast-x-output) and the trees written by
[**MrBayes, TreeTime and Nextstrain**](#mrbayes-treetime-and-nextstrain-nexus) — and
brings together taxonomy and sequence annotation, protein-domain architectures, sequence
alignments, genome regions, calendar and geologic time axes, and WYSIWYG vector
(PDF / SVG / EPS) export.

**→ [cmzmasek.github.io/archaeopteryx](https://cmzmasek.github.io/archaeopteryx)** ·
**[Download the latest release](https://github.com/cmzmasek/archaeopteryx/releases/latest)**

> **Prefer the browser?** **[Archaeopteryx.js](https://cmzmasek.github.io/archaeopteryx-js/)**
> is the online version: nothing to install. It shares this viewer's file formats,
> "Color by" rules and node-data card, so a tree looks the same in both.

---

## Highlights

- **Integrated annotation** — UniProt / NCBI taxonomy, sequence data,
  protein-domain architectures, alignments and genome regions, straight onto the tree.
- **Calendar & deep time** — tip-dated calendar axes for molecular epidemiology, and
  the full ICS geologic time scale for the fossil record.
- **Publication vector export** — WYSIWYG PDF / SVG / EPS from the renderer that draws
  the screen.
- **Undo & provenance** — every edit is undoable, and every tree-changing operation
  records what it did.
- **Large trees, five layouts** — rectangular (three orientations), circular and
  unrooted, with tip-aligned metadata columns that become rings in circular.
- **Reads what you have** — Newick, NHX, Nexus, phyloXML, Nextstrain / Auspice JSON
  and Nexus, tip-dated labels, and BEAST, MrBayes and TreeTime annotations.

**File → Demo Trees** opens pre-configured examples.

---

## Install

Download the installer for your platform from
**<https://github.com/cmzmasek/archaeopteryx/releases/latest>**. Each bundles its own
Java 21 runtime — nothing else to install.

> The apps are not code-signed, so each platform shows a security prompt on first
> launch (steps below); getting past it once is enough.

### macOS

Take `Archaeopteryx-<version>-apple-silicon.dmg` for Apple Silicon or
`Archaeopteryx-<version>-intel.dmg` for Intel (Apple menu → **About This Mac**: a
**Chip** line means Apple Silicon, a **Processor** line Intel). Open it and drag
**Archaeopteryx** into **Applications**. On the first launch, **right-click** the app
and choose **Open**, then **Open** again; after that, launch it normally.

### Windows

Run `Archaeopteryx-<version>.msi` (it adds a Start-menu entry and a desktop
shortcut, and lets you choose the folder). If SmartScreen warns, click **More info →
Run anyway**.

### Linux (Debian / Ubuntu)

```
sudo apt install ./archaeopteryx_<version>_amd64.deb
```

(or `sudo dpkg -i …`), then launch it from the applications menu or as `archaeopteryx`.

### Staying up to date

**Archaeopteryx has no server, and never will**; it sends and collects nothing.
**Settings → Application → Check for Updates at Launch** (off by default) reads the
public record of the latest release of its repository on GitHub once, after starting;
if a newer version exists, the **Help** menu gains a first line, *New version available:
x.y.z*, linking to it. A failed check is silent.

### If a tree feels slow to draw

**Settings → Application → Diagnostics → Show paint-time / FPS counter** shows, top right,
how long the last frames took to paint (never in an export). On screen, a very large rectangular tree shown whole is drawn
simplified — once twenty or more tips share a pixel row, a subtree thinner than a row is
one line from its root to its deepest tip; zoom in and every branch is drawn. Exports are
never simplified, nor is the screen while branch widths, support as branch colour or
**Break Long Branches** are shown; a branch with a colour of its own in the file is always
drawn while that colour is shown.

### Run from the jar

With no installer for your platform, or for a single self-contained file, run the jar
with **Java 21 or newer** (`java -version`; otherwise install a free OpenJDK such as
[Eclipse Temurin](https://adoptium.net/temurin/releases/?version=21): `brew install
--cask temurin@21`, `winget install EclipseAdoptium.Temurin.21.JDK`, or `sudo apt
install openjdk-21-jre`). The jar bundles every library it needs:

```
curl -L -o forester.jar https://github.com/cmzmasek/forester/raw/master/forester/java/forester.jar
java -jar forester.jar                 # or open a tree directly:
java -jar forester.jar mytree.xml
java -Xmx4g -jar forester.jar big.xml  # more memory for a very large tree
```

---

## Try it: demo trees

**File → Demo Trees** opens example trees, each pre-configured to show a capability
(the demos are bundled in the jar; the same trees and more are in
[`forester/demo/`](https://github.com/cmzmasek/forester/tree/master/forester/demo)):

- **Color Tips by Metadata** — colored by a categorical metadata field
- **Metadata Columns** — tip-aligned color strips and a numeric heat map
- **Metadata in Labels** — six metadata fields per tip: two in the label, four as
  columns
- **Symbol Columns** — tip-aligned marks: a present value filled, an explicit
  "no"/absent value hollow, a missing value nothing; a categorical field in distinct
  colors; the glyph (circle / square / diamond / triangle) chosen per column
- **Stacked Bar Columns** — ten microbiome samples with three read counts
  (*Firmicutes*, *Bacteroidetes*, *Proteobacteria*) as one segmented bar per tip: its
  length the total, its segments the composition. **Normalize stacked bars to 100%**
  (**Tools → Metadata Fields…**) compares composition alone
- **Pie Columns** — the same samples as one pie per tip
- **Pangenome Presence/Absence (Clustergram)** — 100 strains × 40 genes, a table of
  presence certainty (0–4; blank = not assessed) shown as a clustergram (see
  [A heat-map matrix and its column order](#a-heat-map-matrix-and-its-column-order))
- **Sparse Accessory Genome (Two Clustered Orders)** — 50 strains × 18 genes whose
  eight rare genes share no strain: the case for **Clustered (ignoring shared absence)**
- **Protein Domain Architectures** — domains drawn to scale as rounded, colored boxes,
  labelled on the boxes or in a draggable, E-value-aware legend (**Settings → Layout →
  Domain labels**); in circular and unrooted views they ride each tip's spoke. A domain
  without valid coordinates is skipped, and the count is reported on opening
- **Alignment next to Tree** — six vertebrate proteins drawn beside the tree; hover a
  residue for its column, position and properties (see [Sequence alignment](#sequence-alignment))
- **Bat Phylogeny (Taxonomy by Rank)** — 34 species with common and scientific names
  and synonyms, every clade rank-annotated, colored by family (offline)
- **Animal Tree of Life (Nested Clade Levels)** — 25 animals with order, class and
  phylum annotated at once as nested bars in shades of their phylum
- **GTDB Taxonomy (Genome-based)** — Bacteria and Archaea with a GTDB-Tk
  classification, colored by phylum (offline)
- **Ancestral State Pies (Phylogeography)** — a discrete geographic trait as posterior pies
- **Node Age Spindles** — divergence-time uncertainty (point age + 95% HPD)
- **Tree Properties** — a gene family whose **Tree Properties** window (View menu, ⌘I)
  fills every section: name, description, metadata, statistics with histograms, and
  which tips carry which data
- **Break Long Branches** — a fast-evolving outgroup drawn shortened with a break mark
- **SARS-CoV-2 Time Tree (Calendar Axis)** — tip-dated, on a calendar-year axis
- **Phylodynamics (Nextstrain JSON)** — an Auspice v2 dataset with geographic
  ancestral-state pies
- **Filoviridae (Ebola & Marburg) — real data** — colored by species, with host /
  country / year metadata and per-protein accessions
- **Dinosaur Time Tree (Geologic Axis)** — archosaurs, *Archaeopteryx* included
- **Lagomorph Time Tree (Geologic Axis)** — 18 living rabbits, hares and pikas back to the Eocene
- **Ammonite Time Tree (Fossil Ranges)** — an all-extinct clade with FAD/LAD range bars
- **Late Cretaceous Dinosaurs (Geologic Stages)** — narrow enough that the axis bands the *stages*
- **Tree of Life (Deep Time)** — back to LUCA (~3.8 Ga)
- **Tanglegram (Cophylogeny)** — gophers and their lice, side by side

---

## Display controls

Most buttons in the **control panel** on the left are drawn icons — one click each, no
dialog. **Help → Control Panel Cheat Sheet** lists every control now on screen with its
icon and tooltip (**Save as PNG…** for a one-page reference). **Help → Keyboard Shortcuts** lists the keys.

**Theme.** The **sun / moon** button switches light and dark themes, showing the theme
it will switch *to*. The canvas follows, and the choice is remembered.

**More room for the tree.** The **«** beside it hides the control panel; **»** on the strip
that stays, **View → Hide / Show Control Panel** or `⌘B` (`Ctrl+B`) brings it back.
**View → Full Screen** (`⌃⌘F` on macOS, `F11` elsewhere; **Esc** leaves) shows only the tree;
keys, the node menu and dialogs work as usual, and opening a window of its own (a node
window, a report) leaves full screen first. A tree seen whole is refitted, a zoomed one
keeps its zoom. Neither state is remembered for the next start, and **Reset to Defaults**
shows the panel again. On macOS full screen needs the app or `java -jar`; otherwise the
entry is greyed and says why.

**Display Data** (checkboxes, most offered only when the tree has that data) chooses what
a node's label says — **Node Name**, **Taxonomy** code, scientific name, common name and
rank, **Seq** name, gene name, symbol and accession, **Metadata** — and what is drawn:
**Confidence Values**, **Branch Length Values**, **Branch Events**, **Node Events**,
**Domain Architectures**, **Sequence Alignment**, **Genome Regions**. **Show Internal / External
Data** switch the internal and the tip labels; **Visual Styles/Branch Colors** and
**Branch Widths** apply the styles a file carries; **Color Branches** lets the
[Color-by field](#coloring-tips-by-their-data-color-by) paint the branches; **Rollover** gives the hover cards.

**Layout — the five display types.** One row, one exclusive group:

| button | layout |
| --- | --- |
| tree pointing right | rectangular, **root at left** (the classic view) |
| tree hanging down | rectangular, **root at top** |
| tree growing up | rectangular, **root at bottom** |
| open ring with spokes | **circular** |
| free-form star | **unrooted** |

Any layout is one click from any other. Clade marks, HPD and range bars, tip images and
vector export work in all five; metadata columns and time axes in all but unrooted.

**Tree share.** Tip labels, the domain track, the alignment, metadata columns and the
legend column compete for the width; the tree takes its share **first** and they divide
the rest. The **Tree share** slider (under *Node size*) sets it from 25% to 80% (40% by
default, remembered): of the width in rectangular layouts, of the tip-ring radius in
circular, of the fan spread in unrooted — where it also decides where a tip label too long
for its share is cut with an ellipsis (lower the share, zoom in or widen the window to see
it whole). The alignment gives way first (it scrolls; the two domain-width buttons, a
domain bar drawn wider or narrower, trade the domain track against it); tip labels shrink
their font, and are shortened with an ellipsis only at the smallest readable size; clade bands and the legend column are never shaved. In an export
at a fixed size, colour-strip, heat-map, matrix and symbol columns give way too: where at
their own widths they would leave the tree less than its share they are drawn narrower, all
alike, but never so narrow that their names, drawn smaller to fit (down to 6 pt), would run
into each other; bars, stacked bars, pies and text keep their widths. In a circular export
at a fixed size the tip labels are drawn smaller (down to 6 pt) before they are cut, and the
annotation rings narrow to leave the tree its share of the radius — thinner than their names
need where they must, and then without names. The share is a target: a tree crowded by
tracks may get less, with many columns even nothing. With nothing competing, the slider
greys out and says **(no effect)**.

**Phylogram / cladogram.** Three buttons:

| button | what it draws |
| --- | --- |
| ragged branches, ragged labels | **phylogram** — branch lengths to scale, tips end ragged |
| ragged branches, labels in a column | **aligned phylogram** — the same, labels carried to a common column |
| flush branches, labels in a column | **cladogram** — topology only, all tips flush |

**Unrooted** greys the aligned phylogram (no column to align to); **circular** greys the
plain one (labels always go to the outer ring). Your choice is kept per tab and returns in
a rectangular layout. A tree without branch lengths
can only be a cladogram.

**Rectangular style** (**Settings → Layout → Rectangular style**): **Square** (the
default), **Euro Type** (slanted corner), **Rounded** or **Triangular** (clades as
triangles). Set while a radial tree is shown, it takes effect in the next rectangular
layout.

**Zoom, fit and navigate:**

| button | what it does |
| --- | --- |
| **Y+ / Y−** | zoom in / out vertically |
| **X− / X+** | zoom in / out horizontally |
| label rows pushed apart | **expand** along the label axis until labels stop overlapping (`Alt+E`) |
| square frame with arrows | **fit** the whole tree (`Alt+C`, `Home` or `Esc`) |
| landscape frame with arrows | **fit to the window width**, keeping the vertical zoom (`Alt+W`) |
| small ladderized tree | **ladderize**; click again to flip (`Alt+O`) |
| arrow into a bar | back to the **complete tree** from a sub-tree (`Alt+Shift+R`) |
| plain left arrow | **up one level** (`Alt+R`) |
| triangle with tip lines | **uncollapse all** (`Alt+U`) |

The buttons follow the layout. **Root at top / bottom:** fit-to-width becomes
*fit to height*, and the expand glyph turns. **Circular and unrooted:** **Y+ / Y−**
become **+ / −** (one zoom), **X− / X+**
become **rotate counter-clockwise / clockwise** (also `A` / `S`, or `Shift`+wheel);
fit-to-width becomes the **node-label direction** toggle — along the spoke (the
default, where ring neighbours never meet) or flat — showing the state it switches
*to*; expand is greyed. A button that cannot act is greyed.

**Wheel, trackpad and smooth steps.** The mouse wheel zooms; with `Shift` it zooms along
one axis in rectangular layouts and rotates in circular and unrooted. A trackpad or a
free-spinning wheel zooms or rotates by the part of a notch it reports, and on a Mac a
two-finger pinch zooms. A wheel notch, a zoom or rotate button and `A` / `S` glide for
about a tenth of a second; a button held down glides on until it is let go. The glide is
left out above 20,000 tips, and for half a minute once the tree draws too slowly for it;
the arrow and `+` / `−` keys always step at once.

**Collapsed clades** are drawn as a **wedge** from the node to its nearest and farthest
tips (at most two and a half rows tall), filled in the colour most of its tips wear under
**Color by**. Its label names the clade — the node's name, else a Color-by value 95% of
its tips share ("Cow · 12 tips"), else their shared name prefix — with the tip count. A
search hit inside outlines the wedge, adds `[found/total]` and keeps it bright under **Dim
Non-Matches**; all tips hit fills it and bolds the label.

**Collapsing a clade changes the drawing, not the numbers.** Legend counts, colours and row
order, gradient and size ranges, heat-map scales, and the alignment's conservation and
consensus are over all the tips of the tree shown, those in collapsed clades too. A legend
row whose value only collapsed tips carry stays in its place with its full count, drawn
**greyed**; hover it and it says *Only in collapsed clades*; a click still sets its colour.
A **subtree view** is different: there the numbers are that subtree's own.

**Support dots** (*Settings → Fonts, Nodes and Branches → Show support as*) put one
filled dot, in the branch's colour, on the middle of every branch whose support is at or
above the **Support threshold** — 0.95 of the tree's own scale by default, so ≥ 95%
bootstrap or ≥ 0.95 posterior probability. **Support dot size** sets the dot's diameter
in pixels (5 by default; **Reset to Defaults** restores it). The same control offers
**size-scaled dots** (a dot whose diameter is the support value itself; the size setting
does not apply) and **branch color** (weak support fades toward the background).
**Min. support shown** (same tab) leaves out support values below a fraction of the
tree's support scale.

**Auto-hide Labels** (*Display Data*, on by default) hides a mark only where something
already drawn is in its way:

- tip and clade labels: tip names first, then clade names, larger clades first; a search
  hit's label is always drawn;
- support and branch-length numbers: over another number or a label (in rectangular
  layouts against the tip labels with the root at the left only); in circular and unrooted
  also over a branch;
- branch events: over a label, a number or another branch's events;
- in rectangular layouts, an internal node's name (unless placed right of the node) and a
  clade bar's or bracket's name: over another of its kind, the one nearer the root or the
  larger clade kept;
- support symbols, once rows are closer than the symbols.

A **Color by** / **Size by** tip dot is never hidden. Zoom in and marks come back; untick
it to draw everything, or **Expand** before an export (an export with hidden marks says so).

**The node menu.** A click on a node — left, right or ctrl-click alike — opens a menu
for that node, titled with its name: show its data; switch to its subtree; collapse,
swap or ladderize; colorize; re-root; select; open its sequence, PDB or taxonomy entry; and,
last, everything that changes the tree: edit its data or style; cut, copy,
paste, add; delete. On the root of a **subtree view** it also lists the ways back: **Return to
Whole Tree** and, where that leads to another view, **Move Up One Level**. An entry that does not apply is greyed, with the reason as its
tooltip where there is one. A **shift-click** on a node, a branch or a collapsed
wedge selects or deselects it instead (a branch or a wedge: the tips of its clade).

**Which node am I on?** Pointing at a node gives it a soft **glow** (collapsed wedges
included), and pausing brings up the [node card](#hover-cards). A node
answers within its mark plus 2 px, at least a 9 × 9 px square; where two overlap, the
nearer wins. The glow is the node's own colour (or a neutral accent). With **Shift** held it is the found colour where a shift-click will **add** the node
and muted grey where it will **remove** it, and pointing at a branch glows its clade root
and marks the tips a shift-click would take. The glow never appears in an export.

### Long tip labels ("Shorten Labels")

**Shorten Labels** (*Display Data*, on by default for long names) makes database-style
names readable without touching the data. It drops the **prefix every tip shares** —
counted as shared when at least 95% of tips carry it; the rest keep their full names —
then, if the rest is still long, keeps the **first and last eight characters**:

```
Influenza A virus (A/mallard/Sweden/1/2010)   ->   mallard/../1/2010)
```

It is display only: search, export and accession parsing see the full name. It acts in
**every layout** and on **node names only**: a long scientific name is shortened by
**Abbreviate Scientific Taxonomic Names** (the genus to its initial).

---

## Support values in Newick and Nexus files

Newick and Nexus carry branch support as a bare internal label — `)100:0.05` — with
nothing to say whether `100` is a support value or a clade name. **When every internal
label looks like a support value** (bootstrap percentages, posterior probabilities, a
0–1000 scale), they are read as confidence values, and everything that works on
support works: colouring by it, support symbols, collapsing weak branches. A tree whose
labels are names, or that mixes names and numbers, is left alone.

**Settings → Files → "Treat internal labels as confidence values"**: **Auto** (the
default: only when they *all* look like support), **Always** (every numeric label — the
only choice that helps a mixed tree), **Never**. The same tab has **Replace Underscores
with Spaces** for names, and **Ignore Distance Values Format Errors**, which reads a tree
whose branch lengths are malformed instead of refusing it.

**MAD values are not support.** **Tools → MAD-Root** (Tria, Landan & Dagan 2017) gives
every internal branch its minimal ancestor deviation — how far from a clock the tree
would be if rooted there, *lower is better*. **Settings → Labels & Colors → MAD Confidence Values** shows them before
any support value (`0.12/90`); phyloXML keeps them (`type="MAD"`), and rerooting any
other way removes them. Support symbols, colouring and collapsing by support, the
Support / Confidence search and the support statistics all ignore them, and Newick /
Nexus write the branch's real support.

### What gets written back out

**Support values are saved by default**, in square brackets — `)0.3[95]` — and read back
the same way. **Settings → Files → Newick / Nexus Saving** can write them as **internal
node names** instead, or leave them out.

**Nexus files carry their sequences** as a `Characters` block, and opening the file
brings them back. No matrix is written — and a comment in the file says why — when the
sequences differ in length (not an alignment) or two tips share a name. A tip without a
sequence gets a row of `?` (missing, not a gap).

**A tip with nothing to name it** — no name, taxonomy or sequence — is written as
`node1`, `node2`, … by position, so the file stays readable and the Nexus taxon list
complete. Internal nodes without labels stay unlabelled.

---

## Coloring tips by their data ("Color by")

**Color by:** (left panel) colors every tip, and the branches leading to it, by one field — taxonomy (code, scientific
name, common name), sequence (name, symbol, gene name), or any metadata field (`host`,
`country`, `year`, …). A category gets one color per value; a number individual colors
or a gradient. Archaeopteryx.js uses the same rules, so a tree colors identically in
both.

**Which fields are offered, in order.** A field named for a rank above species (genus,
family, order, … in any namespace: `vipr:Genus`, `ncbi:order`) comes first when its
values are names, cover at least two thirds of the tips and repeat. Then, best first:
clean categories; numeric fields; very wide categories (more than 20 values); *In-Group* /
*Out-Group* fields; sparse fields (under two thirds of the tips); categories whose values
barely repeat. **Never offered:** a single-valued field, an identifier-like text field (a
different value on every tip), a field some tip carries twice, and fields about the
*record* — ids, accessions, taxon ids, authors, data-use terms, embargo dates. On a tree
that states branch events, a field named `mutations` (TreeTime's text of the same
mutations, in any namespace) is not offered as text either; one holding only numbers
(a count of mutations) is offered like any other number. A field
named for a **date** or **month** is offered only when every value is a number (a year, a
month 1–12, Nextstrain's `num_date`), and then as a number.

**A tree opens already colored** by the first offered field that is not a very wide
category, unless a figure saved with it says otherwise; a field you chose is never
overridden. **Settings → Labels & Colors → Auto-color a newly opened tree** turns this off.

**The branches are colored too** (**Color Branches**, a checkbox above *Display Data*,
offered where the tree has a field to color by, on at first, saved with the figure). A
branch wears the color of what it leads to: its node's own value (a tip, or an internal
node with an inferred value), else the one value everything below it shares. A clade of
mixed values, or one holding a tip without a value, keeps the default color, so a colored
branch means "everything below is this". Under a gradient each tip's branch has its own
color. While the field paints the branches, the tree's own branch colors are not shown;
**Colorize Subtrees**, once applied, paints the branches instead, and so does support
shown as branch color. Demo: `color-branches.xml`.

**The legend** is a draggable card (double-click sends it home). Each row shows a color
and its tip count; `[by count]` / `[A-Z]` flips the order; long legends show the top 20
with *show all*. Tips with **no value** are counted in a dashed-circle row pinned last
(they draw no dot). Click a row to give that value your own color; *Use Automatic
Color* undoes it.

**The legend gets a column of its own** at the right of a root-left tree; a legend dragged
away floats where it was put. Beside clade bars or brackets, which hold the right edge, it
starts at the top left instead. Where the column would take more than 40% of the width, or
leave the tree less than its smallest **Tree share**, the window has no column: the legend
goes to the empty strip above the tree when it fits there, else it floats at its corner.
An export at a fixed size first draws the legend smaller (down to 6 pt) to keep the column;
failing that it puts the legends, one sent to the top left too, in a band across the bottom
of the page — at most a third of the page, half where even 6 pt needs more — and only then
treats them as the window does. Where its tip labels are under 11 pt, the legends are drawn
at the labels' size. Off: **Settings → Layout → Legend in Its Own Column**.

**Numeric fields.** A field is numeric only when **every** value is a plain decimal
(`12`, `-0.5`, `1e3`); `0x1A` or `Infinity` make it a category. Spellings of one number
(`1`, `1.0`, `+1`) are one value. Up to ten distinct numbers are treated as codes (H5N1
vs H5N2) with individual colors; more become a **gradient**. Up to twenty, a
`[colors]` / `[gradient]` legend control flips between the two.

**Values are grouped for coloring** — spelling variants (`Human` / `human` /
`homo_sapiens`), `host` qualifiers after `;`, `country` subdivisions after `:`
(`USA:CA` = `USA:IL`), and unambiguous animal synonyms (`swine` / `porcine` / `Sus
scrofa` → **Pig**; `bovine` / `cattle` → **Cow**; `Homo sapiens` → **Human**; …). A value
of only underscores, or only a qualifier, is no value. Display only: stored values,
search, exports and the node window keep them verbatim. Taxonomy and sequence fields are
never grouped.

**Colors are stable.** A value keeps its color through subtrees, collapses and deletions.
A subtree never changes the offered fields or the chosen one, and edits or undo keep your
field while any tip carries it. Switching the palette
(**Settings → Labels & Colors**: Default or Colorblind-friendly) or **Reset to Defaults**
reassigns colors. The values of a color-strip or symbol column and the states of the
ancestral-state pies keep their colors in the same way; those use one fixed palette.

**Size by** scales each tip symbol by a numeric field, so one symbol can encode two
fields.

---

<a id="annotation-fields-columns-or-labels"></a>

## Metadata fields: columns or labels

Tips often carry a host, a country, a clade, a year, an accession, a passage history.
Archaeopteryx reads them all (phyloXML `<property>` elements, **File → Import
Metadata**, BEAST or Auspice files) and **Tools → Metadata Fields…** decides how
each is shown.

**Import Metadata** follows one convention in both viewers: a column becomes a
`meta:` metadata field named after its header, spaces written `_` (menus show "Collection
Date"); an `ns:name` header is kept as is; a column whose every filled cell is a number
is stored as a number; the table's value replaces the tip's, an empty cell changes
nothing. What a tip states about its **branch** (a mutation read as an event, any
per-branch field) is not changed by a table: such a cell is left alone and the report
says how many were. You choose the key column and what it matches on the tips (name, accession or
taxonomy), with a preview before anything is written. Tab-, comma- or
semicolon-separated, fields may be double-quoted, `#` lines are skipped. **Import
Metadata from URL…** reads the table from the web (a Google Sheet published as CSV, say);
**Re-import Metadata** fetches the last file or URL again with the same choices.
The address is saved with the tree for Re-import, so an address that carries a user name or
password (`https://user:password@...`) is refused and nothing is sent.

**Each field gets exactly one role:** a tip-aligned column, part of the label, or not
drawn.

A ticked field is drawn. **All** / **None** tick or untick every field and leave the
dialog open; a field keeps the role its row shows.

### The roles

| "Show as" | what it draws |
| --- | --- |
| **Color strip** | a filled cell per tip, coloured by category |
| **Symbol** | a glyph — filled when present, hollow when explicitly `no`/`n`/`absent`/`0`/`false`/`-`, nothing when missing; circle / square / diamond / triangle per column |
| **Heat map** | a cell coloured by the value's place in the numeric range |
| **Heat map (matrix)** | as above, all matrix columns sharing **one** scale and legend, drawn as a contiguous grid (a clustergram) |
| **Bar** | a bar whose length is the value's fraction of the range |
| **Stacked bar** | several numeric fields merged into one segmented bar per tip — absolute, or normalized to 100% |
| **Pie** | several numeric fields merged into one pie per tip |
| **Text** | the raw value as a column of text |
| **In tip label** | the value appended to the label |

Heat-map cells at least 5 pixels on their shorter side, on a heat map of at most 60,000 cells, get a thin
border in a darker shade of their own colour, so neighbouring cells with the same value stay countable.

The roles follow the data: numeric fields get heat map / bar / stacked bar / pie,
categories get strips and symbols. A field with one value everywhere, or a different one
on every tip (an accession), is offered as text or label only; a field only on internal nodes can only go in the label.

### In the label

Label metadata is drawn as **values only**, joined by ` | ` — `EPI1731 | E3` — so a value
that contains a comma still reads as one field; the
full list is one hover away in the [node card](#hover-cards) and in
**Display Node Data**. The **↑ / ↓** buttons set the order of the columns and of the
label; a column can also be dragged by its header (a matrix can order itself — see
[below](#a-heat-map-matrix-and-its-column-order)). Choosing a label field ticks
**Metadata** for you. By default every field not shown as a column is in the label;
**Settings → Reset to Defaults** restores that.

### A heat-map matrix and its column order

**View → Clustergram** builds one grid from a table of numbers per tip (gene
presence/absence, abundance, expression): numeric fields become **Heat map (matrix)**
columns on one scale, categorical fields colour strips (single-valued fields are left
out), and the tree is laid out root-left with aligned tips — dendrogram, labels,
matrix, column names across the top. The matrix is drawn in the rectangular layouts and,
as rings, in circular.

**View → Order Matrix Columns** sets the column order for the tab:

| Order | the columns are placed … |
| --- | --- |
| **Clustered (co-occurrence)** — the default | so that columns whose values agree across the tips sit together |
| **Clustered (ignoring shared absence)** | the same, but a tip where *both* columns are 0 is left out — columns sit together because they occur in the same tips, not because they are missing from them |
| **Same as Table** | as the file or imported table lists them |
| **Alphabetical** | by name, ignoring case |
| **Frequency** | highest mean over the tips with a value first (on 0/1 data, the fraction carrying it) |
| **Manual** | where you put them |

Only matrix columns move, and only among matrix places. A blank cell (*not assessed*)
never counts as 0. In a **subtree view** only the columns its tips carry are drawn, and the
matrix is scaled and clustered over its tips; the whole tree keeps every column. Hover a
cell to read the tip, the column and the number (see [Hovering a cell](#hover-cards)).

**The clustered orders draw their tree** above the column names, each merge at its
height, to scale. Read it: neighbouring columns can belong to different clusters, and
only the dendrogram tells them apart. It disappears when you move a column by hand, and
is not drawn in circular.

**Clustered** is complete-linkage clustering on Euclidean distance; a tip missing either
value is left out of that pair, so the order is that of R's
`hclust(dist(t(m)), method = "complete")`. Euclidean distance counts two genes *absent* from
the same strains as alike, so rare genes clump while sharing no strain. **Clustered
(ignoring shared absence)** uses the **Bray–Curtis** dissimilarity, `sum|x − y| / sum(x + y)`
over tips where both have a value (the default of `vegan::vegdist()`; Sørensen–Dice on 0/1
data); it is for values of 0 or more
([`sparse-accessory-genome.xml`](https://github.com/cmzmasek/forester/blob/master/forester/demo/sparse-accessory-genome.xml)).
Use **Same as Table** when the table already groups its columns.

**Drag a column's header** (in circular, its ring) to move it — a marker shows where it
lands, and a plain click still shows its legend — or use **↑ / ↓** in **Tools →
Metadata Fields…**. Moving a matrix column switches the tab to **Manual**; moving it
back, or moving only a colour strip, does not. A saved figure reopens with its columns
as saved, in **Manual**. **Reset to Defaults** returns every tab to **Clustered**.

- Complete linkage: Sørensen T (1948): "A method of establishing groups of equal
  amplitude in plant sociology based on similarity of species content and its
  application to analyses of the vegetation on Danish commons", *Biologiske Skrifter*
  5(4):1–34.
- The clustered heat map: Eisen MB, Spellman PT, Brown PO, Botstein D (1998): "Cluster
  analysis and display of genome-wide expression patterns", *PNAS* 95(25):14863–14868,
  doi:10.1073/pnas.95.25.14863.
- The Bray–Curtis dissimilarity: Bray JR, Curtis JT (1957): "An ordination of the upland
  forest communities of southern Wisconsin", *Ecological Monographs* 27(4):325–349,
  doi:10.2307/1942268.

**Where it works.** Columns are drawn in the three rectangular orientations and in
circular (as rings, with the legend). **Not in unrooted**; the tab keeps its columns and
draws them again when you switch back. Fields **in the tip label** work in
all five layouts.

## Your figure is saved with the tree

Save a tree as **phyloXML** and its figure is stored with it and restored on reopening:

- the **layout** — rectangular (root left, top or bottom), circular or unrooted — and
  phylogram, aligned phylogram or cladogram
- **which labels are drawn**: every Display-panel checkbox
- the **metadata columns**, with their types and symbol shapes
- the **clade marks**, with their ranks and label angles
- **colour by**, **size by**, the **ancestral-state pie** trait and the pies' size, and
  the metadata fields shown in the labels
- the **gene track**'s anchor, family prefix and gene names

Each tab keeps its own figure. The **×** on a tab asks before discarding unsaved
changes, like **File → Close Tab**.

- **What the figure says wins** over what Archaeopteryx switches on for the data when a
  tree opens: confidence values, node events, branch colours and widths, domain
  architectures and the alignment come back on or off as saved, and so does the choice of
  phylogram, aligned phylogram or cladogram. A tree without branch lengths still opens as
  a cladogram.
- **Only phyloXML carries it** — Newick and Nexus have nowhere to put it.
- **The theme is not part of it** — fonts, colours and light/dark stay the reader's own.
- **A figure from a newer version still opens**; what this version cannot draw is
  skipped.

### Clearing every overlay at once

**Tools → Clear All Overlays** switches off metadata columns, clade marks, colour by,
size by, ancestral pies and the metadata in the labels in one action, and nothing
else: layout and labels stay.

## Exporting figures

**File → Export to PDF / SVG / EPS / PNG / TIFF / JPG file** writes what the window shows,
drawn by the same renderer; **Copy Image to Clipboard** puts it on the clipboard for a
document or slide. PDF, SVG and EPS are vector files; their text is drawn as outlines
(for SVG and EPS, **Outline Fonts** off keeps it selectable, at the risk of a substituted
font). The fonts are bundled — **Source Sans 3** (the default), **Liberation Sans**
(Arial / Helvetica metrics) and **Noto Sans** (the widest character coverage), chosen
under **Settings → Fonts, Nodes and Branches → Tree font** — so a figure looks the same
on every machine. A figure exported while **Auto-hide Labels** hid marks says so.

**Settings → Graphics Export:**

| setting | what it does |
| --- | --- |
| **Export at a fixed figure size** | lays the whole tree out to fill an exact width × height, in mm, inches or pixels (presets: 85 mm and 170 mm), at a set DPI for raster files. Tip labels start at your font size and shrink only as far as the page needs, down to 6 pt (in rectangular layouts for the rows too); names that still do not fit are cut with an ellipsis. The domain track takes at most a quarter of the page. At the bottom of a root-left tree its name gets a band of its own, and legends without a column one below it |
| **Raster export scale** | without a fixed size, renders PNG / JPG / TIFF at 1–8 × the window's size |
| **Limit to Visible ('Screenshot')** | PNG and JPG of the visible part only |
| **White Image Background** | exports in the light theme, whatever the window's theme |
| **Transparent Background (PNG)** | a PNG without a background |
| **Export in Black and White** | no colour |
| **Antialias (export)**, **PDF line width** | edge smoothing of raster files; the line width of a PDF |

`aptx_render` draws the same figures from the command line
([below](#rendering-figures-from-the-command-line)).

## Saving trees and exporting data

**File → Save Tree As…** writes phyloXML (with [the figure](#your-figure-is-saved-with-the-tree)),
Newick or Nexus; **Save All Trees As…** writes every open tree to one file. **File →
Export Node Data (TSV)…** writes the tips' names, taxonomy, sequence data, branch lengths
and metadata as a table, and **Export Sequences (FASTA)…** their molecular sequences —
for the subtree shown, or only the search hits or selected tips when there are any.

## Viewing and editing node data

Two entries of the node menu (click the node) open its data — taxonomy, sequences,
support, a date, a distribution, a reference, metadata — in a window of its own:
**Display Node Data** (read-only) and **Edit Node Data**. The page is one scrolling list of
foldable sections — **Basic**, **Taxonomy**, **Sequences**, **Events** (internal nodes),
**Date**, **Distribution**, **Reference**, **Metadata** — with data-bearing sections
open. The header says what the node is: external or internal, children and tips, depth,
distance from the root.

- **Nothing reaches the tree until Write to Tree** (⌘↩ / Ctrl+Enter, or Enter in a
  field); the title shows **•** while changes are unwritten, and **Close** asks whether
  to write, discard or stay.
- **Values are checked as you type** — a branch length that is not a number, a taxonomy
  code that is not 3–5 capitals or digits, an unknown rank, a bad DOI or URL, a latitude beyond
  ±90 — and **Write to Tree** stays disabled until all are valid.
- **Only what you changed is written.** Untouched branch lengths keep every digit; data
  the editor does not show (sequence annotations, lineages, polygons) survives.
- **Display Node Data follows the node**: when something writes to it — another window, an
  import, a tool — the window shows the new values; an Edit Node Data window keeps what
  you are typing.
- **Several sequences per node** (a protein and its mRNA): one card each, **+ Add
  sequence** / **×**. The sequence box counts residues and cleans pasted text on write.
- **Links in Display Node Data** open the record in your browser: a taxonomy identifier in
  its provider's database (NCBI or UniProt Taxonomy; the scientific name the same page, the
  code UniProt's mnemonic search); an accession or cross-reference in the database its
  source names (UniProt; NCBI Protein or Nucleotide, by the accession's format; NCBI Gene;
  InterPro; Pfam; Ensembl; ENA; Pathoplexus; BV-BRC for a `fig|…` feature id whose source
  is BV-BRC or PATRIC; PDB at RCSB); a domain its Pfam entry (else an InterPro search); a
  DOI at doi.org; a web address itself. In a metadata field named for PDB identifiers
  (`pdb_ids`, `pdb_id`, `pdb`, `pdb_entry`, … in any namespace) each identifier (`4KQZ`,
  `4KQZ_A`) links to its RCSB entry. What Archaeopteryx does not know — a common name, an
  unknown source, an identifier under another field name — stays plain text. The node
  menu's **Open Taxonomy DB**, **Open Sequence DB** and **Open PDB** open the same pages
  (several PDB entries as a submenu, in pages of twenty; none: greyed, saying so).
- **Metadata is a table** — reference, value, unit, datatype, applies-to — with
  **+ / − metadata field**. References and units need a namespace prefix (`data:depth`,
  `METRIC:m`); an `xsd:decimal` value must be a number. *Color by*, *Size by* and the
  metadata columns see a new metadata field at once.
- **Emptying a section removes it.**
- **One write is one undo step**, recorded in the tree's description.

## Tree properties, statistics, and the tree as text

**View → Tree Properties…** (⌘I / Ctrl+I, or double-click the tab) opens the tree's own
page. Editable at the top: the **name** (also the tab title), the **description** (the
tools append to it when they change the tree), and phyloXML metadata — an
**identifier** and provider, the tree **type**, the **branch-length unit**, and
**re-rootable** (untick it and the rooting tools grey out). The editing rules are those
of the node window.

Below, computed live:

- **File** — path, format (sniffed, not guessed from the suffix), size, modified,
  unsaved changes.
- **Structure** — tips, internal nodes, branches, rooted, binary or how many
  polytomies, depth, height, collapsed clades.
- **Branch lengths** — how many, median, mean ± sd, min, max, total, zero-length and
  negative branches, ultrametric, and a histogram (hover a bar).
- **Support values** — per kind (bootstrap, posterior, …), with its own histogram.
- **Annotation coverage** — how many tips carry taxonomy (and an identifier), distinct
  taxonomies, sequences, molecular sequences, domain architectures, dates,
  distributions, references; named internal nodes; event totals; every metadata field with
  its node count.
- **Time axis** — for a dated tree: axis type, dated nodes, unit, root age or most
  recent date.

One window per tab; it re-reads the tree after every change, keeping unwritten edits.

**View → as phyloXML / as Newick / as Nexus** shows the tree as text — what *Save As*
would write — in one window with a format switcher. Markup is muted so names stand out;
keywords and attribute names take the accent colour. **Find** (⌘F) steps through hits with ↩ /
⇧↩; **Wrap lines**, **Copy**, **Save As…**. It regenerates after the tree changes.

<a id="hover-cards"></a>
**Hovering a node** shows a card — name, distance to parent, date, depth, support,
taxonomy, each sequence's accession and symbol, events, metadata, and for an internal
node its tip count.

**Hovering a cell** of a metadata column shows the tip, the field and its value, and
for a heat map the scale the colour came from. A never-filled cell reads *not assessed*,
not 0; a stacked-bar or pie cell lists every series. Rectangular layouts and the
circular rings.

**Hovering a protein domain** names it, with its E-value if it has one, the residues it covers
(`185–445 (261 aa)`), the protein length, the tip and the accession if present. A
**left click** opens it at InterPro — the **Pfam entry** when it has a Pfam accession
(`PF00069`), else a **search for its name**, labelled as such. It is only a link; nothing
is fetched. It answers only for boxes really on screen — not for domains above the
E-value threshold, nor tracks **Auto-hide Labels** dropped. **Display Data → Rollover**
switches all three hovers off.

## Re-rooting

Re-root with **Root/Reroot** in a node's menu (click the node), or with **Tools →
Midpoint-Root**, **Tools → MAD-Root** or **Tools → Best Clock Root** (**Analysis → GSDIR**
chooses a root too). Each is undoable and adds a sentence to the description.

**Branch Events** (*Display Data*; offered, and ticked, when a tree states any) writes
the events a tree states on its branches, such as mutations, along those branches in all
five layouts: a branch's first three, then how many more
(`S:D614G, S:N501Y, nuc:A123G, +5 more`). With **Auto-hide Labels** on, events give way to
names, numbers, other branches' events and, in circular and unrooted, other branches;
switching them on removes no name or number. A text that would run off the canvas is not
written. The root's events are not written along a branch (it has none). A node's hover
card lists the first ten events of its branch, **Display Node Data** all of them. The
search has the field **Branch Events**, and **Any Text** reads it. The Triangular type
shows none. The switch is saved with the figure.

**Best Clock Root** puts the root where the [clock plot](#clock-plot)'s line fits best:
the place with the least sum of squared residuals of the plot's own regression (tip date
against divergence from the root, tips only). Only a place where divergence *grows* with
time counts, so the root chosen can fit slightly worse than one with a rate of zero. It is
offered on a divergence tree whose tips are dated and whose
ancestors are not (greyed otherwise, with the reason), not in a subtree view. Three
answers change nothing: the root is already the best one; no branch's best fit rises;
the tree has negative branch lengths, no branch with a length, or a single branch above
its first split. A collapsed clade the new root falls inside is opened. The description
records the rate and R² found. Demos:
`best-clock-root.xml` and its twin `best-clock-root-none.xml` (no clock root).

**Trees that cannot be re-rooted** — the controls grey out, with the reason as tooltip:

- a tree its phyloXML marks `rerootable="false"` (a reconciled gene tree, say);
- a **time tree** — most internal nodes dated (a chronogram, a BEAST MCC tree, a
  Nextstrain tree): its branch lengths are times from its root. A tree with only its
  *tips* dated can be re-rooted.
- a tree that states **events on its branches** (`aptx:branch_event` properties on the
  parent branch, such as mutations read from a TreeTime or Nextstrain file): a new root
  would turn some of them around. phyloXML keeps the events; a tree saved as Newick or
  Nexus is saved without them. Demo pair: `branch-events.xml`, `branch-events-none.xml`.

**A warning when internal nodes carry data.** A name, taxonomy, a sequence, events, a date,
metadata or other node data on an internal node describes its clade, and re-rooting changes the clades
between the old and new root. Before such a re-root Archaeopteryx says how many —
*"This tree has data on 12 internal nodes. Re-rooting changes the clade of 4 of them, so
their data may no longer describe them."* — and you choose **Re-root** or **Cancel**.
Branch lengths, support and colours do not count.

**Unrooted trees.** When the file declares the tree unrooted (phyloXML `rooted="false"`,
Nexus `[&U]`) *and* it is shown **unrooted**, values that only mean something relative to
a root are left out: hovering an internal node lists the **tips around** it (`2 · 3 · 5`)
instead of distance, depth and tips below; a tip shows its branch length but no depth;
the node window omits an internal branch length; the Depth, Distance from Root and Clade
Size searches and the Depth / Height statistics are not offered. A plain Newick tree
declares nothing. Demos:
[`unrooted-node-data.xml`](https://github.com/cmzmasek/forester/blob/master/forester/demo/unrooted-node-data.xml),
[`not-rerootable.xml`](https://github.com/cmzmasek/forester/blob/master/forester/demo/not-rerootable.xml).

## Undo and redo

**Edit → Undo** (⌘Z / Ctrl+Z) and **Redo** step through the current tab's tree edits, 25
deep, each item naming its operation (*Undo Collapse Clade*). Undo snapshots the whole
tree before each change, so it covers everything alike: rerooting (midpoint, MAD and the
best clock root too), ladderizing and ordering, swapping and deleting nodes or subtrees, cut and paste,
node-data and tree-property edits, node styles and branch colours, collapsing, and every
data tool that writes into the tree — fetch, infer ancestor taxonomies, extract data or
dates from labels, import metadata, import GTDB taxonomy, load alignment, write clade taxa.
Reconciliation opens its results in a **new tab** instead.

- **Display settings are not edits** — checkboxes, layout, legend colours, shown fields.
  **Settings → Reset to Defaults** resets those.
- **Looking is never an edit** — only **Write to Tree** makes a step, one per write.
- **Open windows survive an undo**: a node or Tree Properties window re-reads its node
  from the restored tree, keeping unwritten edits. If the node is gone, the window says
  so and cannot write until an undo or redo brings the node back.

## Editing and pruning the tree

Besides the node menu (cut, copy, paste, add, delete, swap, ladderize, node style):

- **Tools → Delete Selected Tips** / **Retain Selected Tips** — remove, or keep only, the
  selected and found tips.
- **Tools → Select Representative Tips…** — groups tips close in tree distance and keeps
  one per group (the most central, or the most divergent), by a distance cutoff or a
  target number; it highlights them and can extract them into a new tree, leaving this
  one unchanged. Selected or found tips can be kept from removal.
- **Tools → Collapse Branches** — turns branches with support below a threshold, or
  shorter than one, into polytomies.
- **Tools → Node Style for Selected Nodes…** — font, colour and node mark of every selected
  or found node at once. **Delete All Visual Styles From Nodes** and **Delete All Colors
  From Branches** remove them.
- **File → New** — a one-node tree, to build by hand.

## Filling in data from labels and databases

- **Tools → Extract Data from Labels…** reads UniProt or GenBank / RefSeq FASTA-header tip
  names into accession, description, gene and taxonomy fields and shortens each name to its
  accession — offline, filling only empty fields.
- **Tools → Fetch Sequence & Taxonomic Data** looks up each tip's UniProt, RefSeq or
  GenBank accession and writes the sequence record — sequence, names, GO terms,
  cross-references, the organism and its source features (such as the country) — onto
  the node, then the organism's NCBI lineage, taxonomy identifier and, where NCBI has them,
  its rank and common name. Nothing reaches the tree until it stops; cancelled, it keeps
  what it found by then.
- **Analysis → Infer Ancestor Taxonomies** gives each internal node the taxonomy its tips
  share.

All three are undoable and recorded in the tree's description. NCBI lookups are
remembered on disk for 30 days (**Settings → Taxonomy Cache**, where the cache can be
cleared), so a tree of organisms seen before needs no network.

## Gene duplications and speciations

**Analysis → GSDI** labels each node of a gene tree a **duplication** or a **speciation** by
comparing it with a species tree loaded with **Analysis → Load Species Tree…**; **GSDIR**
also re-roots the gene tree where it implies the fewest duplications. Without a curated
species tree, **Analysis → Infer Duplications & Speciations (using NCBI taxonomy)** builds
one from the NCBI taxonomy of the tips — an approximation, since a classification is not
a phylogeny. The results open in a new tab; **Node Events** (*Display Data*) marks them.

- Zmasek CM, Eddy SR (2001): "A simple algorithm to infer gene duplication and speciation
  events on a gene tree", *Bioinformatics* 17(9):821–828.

## Searching trees

Two **search boxes** (**A** and **B**) highlight matches: by A in **red**, by B in its
colour, by **both** in **teal**. B's colour (**Settings → Labels & Colors →
Found/Selected colors**) is **Electric Violet** (default), **Neon Magenta** or **Emerald
Green**. With both filled, **Combine:** keeps them **independent** (default) or makes one
result, **A AND B** or **A OR B**, which drives the highlight, stepping, counter and
export.

Each box chooses a **Field** and a **Match**:

- **Field** — only fields this tree has. **Any Text** (the
  default) searches every text field and your metadata; or pick **Node Name**, a
  taxonomy field (**Scientific**, **Common**, **Code**, **Identifier**, **Synonym**,
  **Lineage**), a sequence field (**Seq Name**, **Gene Name**, **Gene Symbol**, **Seq
  Accession**), **Annotation**, **Domain**, **Branch Events**, or a metadata field (`data:host`). Numeric
  fields — **Branch Length**, **Support / Confidence**, numeric metadata fields — and
  **structure** fields (`Structure:` **Clade Size (tips)**, **Number of Children**,
  **Depth from Root (edges)**, **Distance from Root**, **Node Type**) find, say, every
  clade over 50 tips or every unresolved node.
- **Match** — for text **contains** (default), **starts with**, **ends with**, **whole
  word**, **regex**; for numbers **equals**, **not equal**, **less than**,
  **at most**, **greater than**, **at least**, **range**.

For a specific text field the box **suggests the values the tree has**, filtered as you
type the way the search will match (prefix, suffix or anywhere; with **Match Case**),
the typed part in bold, ten at most. Only the current term is completed (`kinase, pho`
completes `pho`). **↓ / ↑** move, **Enter** picks and searches, **Esc** closes.

**Match Case** and **Inverse** (the non-matches) apply to both boxes. In a text query `,`
is **OR** and `+` is **AND** (`kinase, phosphatase`; `human + receptor`), literal in a
regular expression. Choices are remembered as you work.

Step through hits with **◀ / ▶** or **View → Find Next / Previous** (**⌘G / ⌘⇧G**), each
centred in view. **Bold Found Labels**, **Dim Non-Matches** and **Pulse Found Nodes**
(**Settings → Labels & Colors**) make them stand out. A **Found / Selected: N** counter at
the right of the menu bar totals the highlighted nodes (hits and manual selection are
one); hover it for the A / B / Selected breakdown.

### Show Only Matches

**Show Only Matches** (control panel, under *Search Options*) takes every tip the searches
do not speak for out of the picture and lays the tree out on the rest, in every layout:

- A **tip** speaks for itself.
- A hit on an **internal node** by its name, a taxonomy field, a branch event or a number
  of its own (branch length, support, a structure field) means its **whole clade**.
- A hit on an internal node in a **metadata or sequence field** (an inferred host or
  region, say) stands only for the tips below it that **state nothing** in that field,
  down to the next ancestor stating another value. Tips stating another value are not shown.

With both boxes filled, **A AND B** shows the tips both speak for, otherwise the tips of
either. **Inverse** shows the tips among the non-matches. A node selected by hand is
highlighted and holds no tip back.

A chip at the head of the legends reads **N of M tips shown**, on screen and in exported
pictures; its **×** (or unticking the box) shows every tip again. A search that matches no
tip hides nothing and says **No tip matches: all N shown**. Where the Color-by legend was
moved by hand, the chip stands on it.

Two hands on the search set it for you:

- **A click on a count in the Color-by legend** shows only that row's tips: **Search (A)**
  asks the row's field for the row's value (every spelling the row folds together, as a
  regular expression; a number by its value). Offered for metadata fields.
- **Dates: From / To** (control panel, under the search boxes) are shown where the tree has
  a numeric metadata field named `num_date` (a decimal year, as Nextstrain and TreeTime
  write it) and the tips are not all on one date. Moving a slider sets **Search (B)** to a
  range of that field; the whole range empties it again.

Both tick **Show Only Matches**, untick **Inverse**, and set **Combine** to **A AND B**
where the other box holds a search that can match.

On screen, the Color-by legend keeps the values Show Only Matches took out: after the rows
shown, dimmed, each with the count it has over every tip (hover: *Not among the tips
shown*). Their counts can be clicked; their colours cannot be changed. An exported picture
lists only what it shows.

The branches on the way to the tips shown are drawn as they are, every length unchanged; a
collapsed clade stays collapsed. Legends, counts, the alignment and the hit stepping
describe the tips shown. **The tree is not changed**: a search looks at every tip; saved
tree files and **Tree as Text** hold every tip; editing, undo, ordering and re-rooting act
on the whole tree, and the picture is narrowed again afterwards. **Export Node Data
(TSV)…** and **Export Sequences (FASTA)…** list the tips shown. **Delete** and **Cut
Subtree** are not offered while tips are held back. A tree saved while it is shown this way
keeps the switch and its searches in its figure and reopens showing the same tips, in the
program and from `aptx_render`; **Reset to Defaults** switches it off.

**Tree from Tips Shown** (the button under **Show Only Matches**) cuts the tips
shown out into a tree of their own, opened in a new tab. A clade left with a single branch
gives way to it, the branch lengths summed. The new tree is named after the one it came
from and the number of its tips (`mammals_12tips`), and its description says which search
showed them. The tree it is cut from, and what that tab shows, stay as they are. The
button is greyed, with the reason, while no search holds tips back and in a subtree view.
Demo: `show-only-matches.xml`.

---

## Time trees & chronograms

Dates from **BEAST / BEAST X** output, an **Auspice / Nextstrain** JSON, the tip labels or
a phyloXML `<date>` are treated alike:

- A **time tree** — most internal nodes dated — is **auto-detected**, marked with a
  **"Time tree"** badge, and given the **right axis per tree from its own dates' unit**:
  **Geologic (ICS)** for millions of years, **Calendar-year** for an epidemiology tree.
  The axis is per tab. Tip dates alone give neither badge nor axis (nothing says the
  branch lengths are years); choose **Settings → Overlays → Time Axis → Calendar** when
  they are.
- **Node-age (HPD) bars / spindles** draw divergence-time uncertainty, **fossil-range
  (FAD/LAD) bars** a fossil tip's stratigraphic duration, and **Color by → date** shades
  tips by sampling date — each turning on by itself when the data is there.

A time axis needs branch lengths that mean time, so a dated tree opens as a
**phylogram**; as a **cladogram** the axis steps aside. The axis **replaces** the plain
distance scale.

### Time | Div: the time or the divergence layout

A tree that says, for every branch, both *how long* it lasted and *how much* changed
along it gets a **Time | Div** toggle (left panel, under the phylogram / aligned phylogram / cladogram buttons).
**Time** lays it out in time, with its time axis; **Div** in substitutions per site.
The divergence is either **recorded** on every node (Nextstrain's `div`) or
**derived** from a clock **`rate`** on every branch (BEAST) as rate × the branch's
length in time — the tooltip says which. It is a display mode: nothing is edited, and
switching back is exact.

- **Time is the tree you opened**: the branch lengths the file states, to the digit, not
  recomputed from the node dates (in a summary tree the two need not agree:
  `beast-lengths-not-heights.nex`).
- **Offered only when both layouts can state every branch**: a date on every node, a
  length on every branch and a divergence for every branch (plain decimals; a rate may not
  be negative), with something to show (not every divergence 0, not every tip on the
  root's date). `beast-rate-missing.nex`, `beast-date-missing.nex`,
  `beast-length-missing.nex`, `beast-rate-spelling.nex`, `beast-rates-zero.nex`,
  `nextstrain-div-missing.nex` and `nextstrain-div-spelling.nex` each break one condition.
- The toggle acts on the **whole tree**, also from a subtree view. A branch that runs
  backwards (a node dated before its parent) keeps its negative length in **Time**, counts
  0 in **Div**, and is drawn at 0 (`beast-negative-span.nex`).
- **Edits keep the two layouts in step** — delete, cut, prune, undo, redo, a new tab.
- **Saving:** phyloXML saved from **Div** reopens in **Div**; Newick or Nexus saved from
  **Div** keeps neither dates nor rates.

### Clock plot

The **Clock plot** button (under **Time | Div**, or in its place) opens a window that
plots each tip's **date** against its **divergence** from the root, with a straight line
through the tips (a root-to-tip regression). Under the plot:

- **Rate**: the slope, in the tree's distance unit (substitutions per site, where the
  file says so) per year, or per unit of the tree's dates where they are not calendar
  years. Negative where divergence falls with time.
- **Root date, by the line** (where the line comes down to the root's divergence) over
  **Root date, in the tree** (none where only the tips are dated).
- **R²** and the number of **Tips** in the fit.

The line is ordinary least squares over the **tips only** (an ancestor's date was
inferred, usually with a clock), not forced through the root; tips share ancestry, so R²
describes the fit and is no significance test. On a BEAST clock-model tree the divergence
*is* time × rate, and the window says so.

The window stays linked to the tree: a point wears its node's colour; pointing at a point
lights its node, and pointing at a tip rings its point; clicking a point or dragging a box
selects tips — the tree's own selection (**Deselect all** clears it); identical samples
are one dot; in a subtree view the plot is the clade's.

**Regression line** shows or hides the line; **Internal nodes** adds the ancestors'
points where they are dated (off at first). The button is offered on a tree with
**Time | Div**, and on a divergence tree whose tips alone are dated (by the file or by
their names; tips only), with three tips or more, not all sampled on one date.
Demos: `clock-plot.nex` (an outlier and four identical samples) and its twin
`clock-plot-one-date.nex` (Time | Div, no clock plot); `root-to-tip.xml` (tips alone
dated).

## BEAST and BEAST X output

Archaeopteryx reads annotated trees from **BEAST**, **BEAST 2** and **BEAST X**, including
**TreeAnnotator** MCC summaries — annotated **Nexus** (`.tree` / `.trees`) and annotated
**Newick / NHX** with FigTree-style `[&key=value, ...]` blocks. Just open the file
(**Settings → Files → "Read [&...] Annotations (BEAST, MrBayes, FigTree, TreeTime,
Nextstrain)"**, on by default; off, an annotation stays a plain comment). `aptx_render`
reads a file exactly as the window does.

| BEAST annotation | Becomes | Turn it on with |
| --- | --- | --- |
| `posterior` | Branch support (confidence) | **Confidence Values**; support coloring / symbols |
| node age `height` / `height_median` / `height_mean` + `height_95%_HPD={lo,hi}` (or `height_range`) | Node age with a 95% HPD interval | **Node Age Bars (HPD)** — on by itself for a dated tree with intervals |
| discrete / geographic traits (e.g. `location`) with posterior state sets | **Ancestral-state pie charts** | the **"Ancestral pie:"** dropdown (appears when the tree has such a trait); their diameter under **Settings → Fonts, Nodes and Branches → Ancestral pie size** (per tab, saved with the figure; 0 = automatic: 2.5 × the node size, at least 10 px) |
| FigTree's `!color` — `#RRGGBB` or, as FigTree writes it, a signed integer (`!color=#-8381639`) | In the tree: the **branch color**. In a Nexus `taxlabels` block (`'NewYork_454'[&!color=#-8381639]`): the tip's **label color** | **Visual Styles/Branch Colors** (branch colors: with **Color Branches** off or no Color-by field) |
| any other field (`rate`, `length_*`, custom traits, …) | A metadata field `beast:<key>` | **Color by**, **Size by**, **Metadata Fields** |

Nothing is discarded; a malformed field is skipped rather than refusing the file. An
annotation may start with anything (`!color` first still has its posterior, ages and
rates read), and a node may carry several `[&...]` groups. (`beast:` means "came from a
bracket annotation", whoever wrote it.) A dated MCC tree opens as a **phylogram** with
**Node Age Bars (HPD)** on.

**Heights become calendar dates when the tip labels say so.** BEAST writes node ages as
unit-less **heights**, but tip names usually carry the sampling date
(`A_duck_Guangdong_12_2000`, `EBOV|KR817226|2014-06-10`). When at least 19 in 20 tips with
a height and a dated label agree on the date of height 0, sampled at different times, the
heights become calendar dates: the tree opens on the **Calendar axis**, and the
description records the conversion. Otherwise it keeps plain heights and gets no axis
(choose one under **Settings → Overlays → Time Axis**). Dates that carry a unit are never
overridden.

Samples dated only to a month or year keep their interval: on calendar time a
**sampling-date uncertainty**, drawn by the Node Age Bars, never a fossil range. When
**every branch** carries a **`rate`**, the tree also gets the
[**Time | Div**](#time--div-the-time-or-the-divergence-layout) toggle.

The node-age overlay has two shapes (**Settings → Overlays → Data Overlays → Node age
shape**): a **Bar** across the 95% HPD interval (the FigTree convention), or a
**Spindle** peaking at the point estimate and narrowing to the bounds (a schematic, not the posterior density).

## MrBayes, TreeTime and Nextstrain (Nexus)

**MrBayes**, **TreeTime** and **Nextstrain / Auspice** write the same `[&key=value, ...]`
annotations, and each is read for what it is. Only `.nex`, `.nexus`, `.nx` and `.nxs` are
Nexus by name; for anything else (`.tre`, `.trees`, `.con.tre`, `.t`, …) the first line
decides.

**MrBayes consensus trees** (`sumt`, `.con.tre`) carry two annotation groups per node
with the branch length between them. `prob` (with `prob_stddev`) is the **posterior
probability**; the **branch length is the one the file states**; `length_mean`,
`length_median`, `length_95%HPD`, `prob_range` and the rest are node data to color by,
search and inspect.

**TreeTime** writes the *same* `date=2003.84` on every node of both `timetree.nexus`
(years) and `divergence_tree.nexus` (substitutions per site). A `date=` becomes a
calendar date only where the parent-to-child date differences reproduce the branch
lengths — so the time tree opens **on the Calendar axis** and the divergence tree does not
(its dates stay descriptions). `mutations="A54G,T92C"` is kept whole, as
`treetime:mutations` (TreeTime's annotations are filed as `treetime:<key>`), and each
mutation is also read as an event on its branch, written as the file writes it (`A54G`;
`S:D614G` where a piece names its own gene). A piece that does not read as a
mutation makes no event. A tree with such events is [not re-rooted](#re-rooting). TreeTime's **Newick**
glues an internal name to its confidence — `NODE_00000161.00` is `NODE_0000016` with
confidence `1.00` — and they are separated on open. Its `auspice_tree.json` (the only
output with full-precision dates) opens as an [Auspice JSON](#auspice--nextstrain-json).

**Nextstrain "download Nexus"** opens like the build's JSON: `num_date` is each node's
calendar date (**Calendar axis**, time tree), `num_date_CI` its interval (**Node Age
Bars**), and `div` the `nextstrain:div` behind the
[**Time | Div**](#time--div-the-time-or-the-divergence-layout) toggle. Values are read as
written (`country=Côte d'Ivoire`). On the **divergence** export (`…_tree.nexus`), whose
branch lengths are substitutions, the dates do not match the lengths, so they stay plain
data (`nextstrain:num_date`, `nextstrain:num_date_CI`) and the tree is not a time tree.

Demos: `nextstrain-nexus.nex`, `treetime-nexus.nex` + `treetime-divergence.nex`,
`treetime-tree.nwk`, `mrbayes-consensus.con.tre`, and a TreeAnnotator tree dated from its
tip labels, `beast-tip-dates.nex`, in the
[demo folder](https://github.com/cmzmasek/forester/tree/master/forester/demo).

## Dates in tip labels

Most epidemiology trees (BEAST, TreeTime, augur, GISAID Newick) carry the **sampling date
in the tip name** — `hCoV-19/USA/CA-1234/2021|2021-03-15`, `A/Texas/50/2012`. Opening such
a tree **offers to extract the dates** (not asked when the tips already carry dates —
BEAST heights count, a height of 0 included); **Tools → Extract Dates from Labels…** runs
it any time. It reads ISO (`2021-03-15`), numeric (`15/03/2021`), month-name
(`01-Dec-2015`), decimal-year (`2021.37`) and bare-year (`…/2012`) dates, shows a
**preview** of every tip before writing, and on Apply sets each tip's `<date>` and a
numeric `data:date`, and the tree gains a **Color by → data:date** gradient. It gets no
time axis from this (see [Time trees](#time-trees--chronograms)). An incomplete date maps to the middle of its interval (`2021` →
mid-2021); an ambiguous one (`05/03`) is read **day-first** by default, switchable in the
preview. Undoable.

## Newick time trees (no dates in the file)

TreeTime and Nextstrain also export time trees as plain **Newick** — branch lengths in
**years**, nothing saying so, in the same shape as their divergence trees. As for
[BEAST heights](#beast-and-beast-x-output), the tip labels settle it: if lengths are
years, each tip's date **minus its distance from the root** is the same date, the root's.
Where the labels agree, **every node is dated** on open (root date + distance), the tree
opens on the **Calendar axis**, the description records the root date — and, being a time
tree, it **refuses re-rooting**. A divergence tree does not pass. The same guards apply:
19 in 20 agreeing, samples at different times, a tree with its own dates never touched. Demo pair:
`newick-time-tree.nwk` and `newick-divergence-tree.nwk` — same topology and labels, only
the first becomes a time tree.

## Geologic time axis

For a tree dated in millions of years, **Settings → Overlays → Time Axis → Geologic (ICS)**
draws the **international geologic time scale** beneath a **phylogram** as two coloured,
named bands — **System/Period** over **Series/Epoch** — so clades read directly against
the Cretaceous, Jurassic, Triassic, ….

The axis is **per tree**, derived from the unit of the tree's own `<date>` values; dates
with **no unit** get no time axis, except a BEAST tree whose tip labels date its heights
(see [BEAST and BEAST X output](#beast-and-beast-x-output)). The Settings dropdown overrides
the axis for the current tab, or turns it off, and a saved tree keeps a deliberate
choice.

The axis runs along the bottom (root left), down the breadth side (root top / bottom),
and as concentric period **rings** in **circular** — a geologic disc. Not in unrooted. In
rectangular layouts it stays pinned in view as you zoom and scroll. A **numeric age
axis** in Ma sits beneath the bands (in circular the annuli are the scale).

The bands **adapt to the span of the tree**, always covering it with some detail:

| The tree spans | Bands |
| --- | --- |
| one or two **Series** (e.g. an all-extinct Late Cretaceous clade) | **Series/Epoch** over **Stage/Age** |
| the Phanerozoic | **System/Period** over **Series/Epoch** |
| into the Proterozoic | **Erathem/Era** over **System/Period** |
| into the Archean | **Eonothem/Eon** over **Erathem/Era** |

Stages exist for the Phanerozoic only. Demo:
**late-cretaceous-stages.xml** (*Late Cretaceous Dinosaurs*).

The tree is anchored by its **root age** — the oldest `<date>`, or **"Set root age…"** —
and each Ma spans one branch-length unit, so a **fossil-only** clade works: an all-extinct
ammonite tree ends at 66 Ma rather than being stretched to the present.

**Settings → Overlays** (off by default, saved per tree):
**Time-Axis Grid Lines** draws faint lines at the finer band's boundaries; **Geologic
Boundary Ages** labels the coarser band's boundaries (*201.4* at the base of the Jurassic).

Names, boundaries and colours are those of the **International Chronostratigraphic Chart**
of the **International Commission on Stratigraphy (ICS / IUGS)**
([stratigraphy.org](https://stratigraphy.org)):

- Cohen, K.M., Harper, D.A.T., Gibbard, P.L. & Car, N. (2025, updated): "The ICS
  International Chronostratigraphic Chart this decade", *Episodes* 48:105–115.

## Fossil range bars (FAD/LAD)

A fossil taxon is known from a *stratigraphic range*, from its **First Appearance Datum**
(FAD) to its **Last Appearance Datum** (LAD). **Settings → Overlays → Data Overlays →
Fossil Range Bars (FAD/LAD)** draws, on a dated phylogram, a capped bar over the terminal
branch of each tip whose `<date>` has a **min/max** (read against the [geologic axis](#geologic-time-axis)).
It turns on by itself when the tree has fossil tip ranges, and is drawn in every
rectangular orientation and as radial segments in circular. The range is the tip's
phyloXML `<date>` (value / min / max), so it works on a tree time-scaled by any tool.

A range needs a **width**: `{0,0}` is none, and so is an interval whose ends differ only in
the last digits of floating-point arithmetic (TreeAnnotator writes an exact date as
`{9.0, 9.000000000000004}`); such a range draws, switches on and reports nothing. On a
tree dated in **calendar years** a tip's interval is not a fossil range but the uncertainty
of a sampling date ("sometime in 2015"): the **Node Age Bars** draw it, the fossil bars
never do.

- Bell, M.A. & Lloyd, G.T. (2015): "strap: an R package for plotting phylogenies
  against stratigraphy and assessing their stratigraphic congruence",
  *Palaeontology* 58(2):379–389.

## Calendar (absolute-date) axis

For a tree dated in calendar years (e.g. a SARS-CoV-2 phylodynamic tree; automatic on a
time tree, a choice on one whose tips alone are dated), **Settings → Overlays →
Time Axis → Calendar (dates)** draws a labelled year / decade ruler: along the bottom
(root left), down the side (root top / bottom), or as labelled **year rings** in
circular. It is anchored at the **most recent tip** — the largest tip `<date>`, or **"Set
most-recent-tip date…"** — and each node's date is its distance from the root back from
there. **Time-Axis Grid Lines** draws a faint line at each labelled year.

## Auspice / Nextstrain JSON

Archaeopteryx reads **Auspice / Nextstrain v2** datasets — the `dataset.json` behind
[nextstrain.org](https://nextstrain.org), and TreeTime's `auspice_tree.json` (which states no
version). Open the `.json` with **File → Open…**, or try **File → Demo Trees →
Phylodynamics (Nextstrain JSON)**. It maps onto features the viewer already has:

- **`num_date`** puts the tree on the **Calendar axis**, and each node's
  **`num_date.confidence`** becomes a **Node Age bar / spindle** — on an internal node
  the divergence-time interval, on a **tip** the sampling-date uncertainty of a sample
  dated only to the month or year (an exact date draws nothing; never a fossil range).
  It is also the numeric **`nextstrain:num_date`**, to **Color by** date.
- **`div`** (cumulative divergence) drives the
  [**Time | Div**](#time--div-the-time-or-the-divergence-layout) toggle: the **time**
  layout (`num_date`, with the calendar axis) or the **divergence** layout (`div`, in
  substitutions/site) — and with it the [**Clock plot**](#clock-plot) of date against
  divergence.
- each **discrete trait** — `country`, `region`, `clade_membership`, `host`, … — becomes a
  **`nextstrain:<trait>`** metadata field to color by, tabulate or search, and each trait's
  per-node **confidence** drives the ancestral-state pies (the **Ancestral pie:** dropdown).
- the **mutations** a branch states (`branch_attrs.mutations`) are read as events on that
  branch, one `aptx:branch_event` each: `nuc:A123G` for a nucleotide change, `S:D614G`
  for a change in gene S, as the file's own keys name them. A tree with such events is [not re-rooted](#re-rooting).

The map, entropy and frequencies panels are not imported.

- Hadfield, J. *et al.* (2018): "Nextstrain: real-time tracking of pathogen
  evolution", *Bioinformatics* 34(23):4121–4123.

---

## Annotating clades by rank

**Tools → Annotate Clades by Rank…** draws nested rank brackets — genus inside family
inside order — from the tree's own taxonomy, or a shaded clade with the bracket that
groups it:

| Mode | What you get |
| --- | --- |
| **Shaded boxes** | a translucent wash behind each clade, in the clade's colour, *named in the legend* or *named beside each box* |
| **Bars + labels** | a solid colour bar per clade past the tip labels, with the taxon name |
| **Brackets `]` + labels** | the same, as a black-and-white bracket (no colour key) |

The mode is the main rank's. Up to two more ranks go under **Additional nested levels** as
bar or bracket columns: with Bars or Brackets they follow the main rank's style; with
Shaded boxes you choose *drawn as bars* or *drawn as brackets*, and the columns sit past
the boxes (see below).

To **remove the marks**, pick *(none) — stop drawing the clade marks* at the top of the
rank list (offered only when there are marks). It removes the drawing only: clade taxa you wrote into the tree stay
(undo them with **⌘Z**). **Reset to Defaults** clears the marks too.

### More than one rank at once

Nested columns stand finest nearest the tips. Colours are
**hue-banded** — each broadest-rank clade owns a slice of the colour wheel and the clades
inside are shades of it; a single rank gets the plain palette. Containment is read from
the **tree**; a clade whose broader rank is unresolved is drawn desaturated.

With **Shaded boxes** (genus boxes with family brackets), a column at the **same rank**
as the boxes names each box, one legend row per taxon. Demo:
`clade-boxes-with-brackets.xml`.

- **Label angle** of each bar or bracket level (*Vertical / Diagonal / Horizontal*);
  Horizontal suits many small clades.
- **Skip single-member clades** (on by default) drops bars and brackets for one-tip taxa; a
  shaded box is never skipped.

The legend has a block per rank that needs a key (bars, and boxes named in the legend);
click a row to recolour that taxon. It belongs to whichever of the clade marks and
**Tools → Colorize Subtrees via Taxonomic Rank** you applied last. Both have their own
colours, except that a taxon **Color by** also shows wears its Color-by colour; colorized
subtrees keep the branch colours they were given. Where this legend would only repeat the
**Color by** legend — one rank, the same taxa in the same colours and counts — it is not
drawn: the one legend keys both, and recolouring a row there recolours the marks too.
In a **subtree view** the legend lists only the taxa of that subtree's tips, counted there,
in the colours they have on the whole tree; a subtree none of whose tips is placed shows no
such legend. Collapsing a clade changes no count in it; a taxon only collapsed tips are
placed at is greyed.

A **collapsed clade** counts as its one row in every mark that holds it; a clade hidden
inside it has no mark until it is opened (the legend still lists and counts it).
The wedge's row in the metadata columns and in the alignment is empty.

**Named beside each box** draws the names instead of a legend where they fit without
touching another; a name that cannot be placed is left out (unrooted first moves it
outward along its spoke).

**The names** beside bars, brackets and boxes are two points larger than the tip labels, and
at least 11 pt in the window (in an export at a fixed size there is no such minimum). A name
is drawn only where its clade has room for that size — the height of its bar, the width of
its arc or wedge; with the root at top or bottom a box needs the name's whole width — and,
around a circle, only where it does not run off the window or page. **Point at a bar, a
bracket or its square** and a card names the clade, its rank and its number of tips; a shaded
box does so when its name is left out.

### Where it works

The three rectangular orientations, circular (as rings) and unrooted (a box is a sector of
the clade's wedge, a bar or bracket a small square at the wedge's mouth). *Also write the
clade taxa into the tree* makes them real internal-node taxonomies (undoable). Demos:
**Animal Tree of Life (Nested Clade Levels)**, **Bat Phylogeny (Taxonomy by Rank)**,
`clade-boxes.xml` and its crowded twin.

### Where the taxa come from

The dialog asks **Taxa from:** before anything is drawn, and so does **Tools → Colorize
Subtrees via Taxonomic Rank**:

| Source | What places a tip |
| --- | --- |
| **The tree's own annotations** (offline) | its `<taxonomy>` at the rank, else a field named for the rank **in any namespace** (`vipr:Genus`, `BVBRC:species`, `repseq:family`, `ncbi:family`, `gtdb:family` — the name after the colon decides), else the nearest ancestor naming one by its taxonomy or its field; nothing is looked up |
| **NCBI and UniProt for every tip; a tip's own identity overrides the tree** (online) | its own annotation or field first; else its NCBI id, its name, or its label looked up; a tip's own identity overrides an ancestor's annotation, which only fills what the databases cannot |
| **The tree first; NCBI and UniProt only for the tips it cannot place** (online) | the tree's annotations; only the tips they leave unplaced are looked up |

The rank chooser lists the ranks the tree names whose taxa **repeat** (at most three taxa
per five placed tips) and, for an online source, the major ranks it could still look up —
each with how many nodes it annotates and what share of the tips the chosen source places.
It opens on the rank naming the **most taxa within two to twenty**. The source is kept per
tab, so an edit, an undo or a navigation redraws the same figure.

### Which tips vote

A clade is a **maximal subtree whose placed tips all name one taxon**; a scattered taxon is
several clades. A tip placed at no taxon **does not vote**: it is swept into the clade
around it (its branch stays grey under *Colorize*, counted as **no value**). An internal
node's own annotation reaches only the tips below it that name nothing; a tip naming
another taxon keeps it, and the node is **reported**, never corrected. Demo:
`rank-no-vote.xml`.

### The ranks

The Linnaean ranks down to species, then subspecies, variety, form, forma specialis,
cultivar, biovar, serovar, pathovar, morphovar, serogroup, serotype, genogroup, genotype,
type, subtype, clade, lineage and variant (with their sub-ranks), and any **clade or
lineage scheme of the file's own** — a field whose name ends in *clade* or *lineage*
(`ird:H5Clade`, `clade_membership`). Spellings fold (`Sub-Species` = `ssp.`). **Strain,
substrain and isolate are not ranks**, nor are `other` and `unknown`.

A name is **never guessed**: a lookup that finds several taxa (*Bacillus* the bacterium or
the stick insect) leaves the tip unplaced and says how to settle it (give the tip its NCBI
id). A tip with an NCBI id, or a UniProt header's `OX=`, is looked up by its id.

### The report

**Report only**, or **Show Report…** after a run, opens a table: per tip its taxon, the
**source** that placed it or why it stayed unplaced, and a note (the ancestor consulted, the
query sent, an annotation the database overrode); contradicted internal nodes get rows of
their own. **Export TSV…** saves it. Demo: `colorize-by-rank.xml` (its deliberate
`Rodentia` mis-annotation shows up as ignored).

### Keeping what was looked up

**Also write each looked-up lineage into the tree as metadata fields** (on by default for
an online source; undoable) stores the lineage as `ncbi:phylum` … `ncbi:species`, as the
[GTDB import](#gtdb-taxonomy) does, so later runs, **Color by** and search work offline.
Demo: `ncbi-lineage-metadata.xml`.

## Checking internal taxa

**Analysis → Check Internal Taxa against Tips & NCBI…** audits every internal node's
`<taxonomy>` against two references and proposes a correction for each finding:

- **the lineages of the tips below it** (from the cache, else from the tips' `ncbi:` /
  `gtdb:` fields, else their rank fields in any other namespace, else their own
  taxonomies): a taxon **no** tip below belongs to is a
  *wrong taxon* (the stick-insect genus *Bacteria* over bacterial tips) and the deepest taxon all those tips share is
  proposed; a taxon only **some** belong to *sits too deep*, with the same proposal; and
  the tips also tell the taxon's **rank** (`genus Felidae` over two cats → *family*);
- **NCBI Taxonomy by the node's id**, when cached or looked up: its name and rank.

The dialog offers to look up online what neither the tree nor the cache holds. The findings
open as a report (consistent, wrong taxon, not shared by all tips, wrong rank, name differs
from NCBI's, unknown to the database, not checked); **Apply corrections** writes the
proposals — a wrong rank or name is corrected in place, a wrong or too-deep taxon replaced
(name + rank + NCBI id) — undoably, with a provenance sentence. Demo: `internal-taxa-check.xml`
(three annotations wrong in three different ways, found offline).

## GTDB taxonomy

For bacterial and archaeal genomes, **File → Import GTDB Taxonomy…** reads a
**GTDB-Tk**-style table — a tip-name column and a classification like
`d__Bacteria;p__Pseudomonadota;…;g__Escherichia;s__Escherichia coli`, as `classify`
writes it — onto a tree whose tips are genome accessions (demo: **GTDB Taxonomy
(Genome-based)**). Each of the seven ranks becomes a categorical **`gtdb:<rank>`**
metadata field, plus a `<taxonomy>` at the most specific rank: **Color by** `gtdb:phylum`, add a
column for `gtdb:family`, search `gtdb:genus`. Entirely offline — reproducible, pinned to
the GTDB release that made your table. Undoable.

- Parks, D.H., Chuvochina, M., Rinke, C., Mussig, A.J., Chaumeil, P.-A., Hugenholtz, P.
  (2022): "GTDB: an ongoing census of bacterial and archaeal diversity through a
  phylogenetically consistent, rank normalized and complete genome-based taxonomy",
  *Nucleic Acids Research* 50(D1):D785–D794.
- Chaumeil, P.-A., Mussig, A.J., Hugenholtz, P., Parks, D.H. (2020): "GTDB-Tk: a
  toolkit to classify genomes with the Genome Taxonomy Database", *Bioinformatics*
  36(6):1925–1927.

## Tip images

**Settings → Overlays → Tip Images** draws a picture at each branch end — a photo, a
silhouette, a specimen — at the height set by **Tip image size** (aspect kept). A tip's
image comes from a **local file** (relative to the tree's folder, or absolute) or an
**http(s) URL** (fetched once, in the background, and cached in
`~/.archaeopteryx/image-cache`, so it works offline afterwards). The reference is read
from a metadata field (`image`, `img`, `photo`, `silhouette`, `picture`, `thumbnail`,
`tip_image`, `image_url`), a taxonomy `<uri>` of type `image_url`, or any metadata value ending
in `.png`, `.jpg`, `.jpeg`, `.gif` or `.bmp` (not SVG). The easy way: an image column in
a table loaded with **File → Import Metadata**. A tree with image references turns Tip
Images on by itself.

Tip images render in **all five layouts** (upright on the spoke in the radial ones) and
in every export. One that cannot load — a missing file, or a URL to a web *page* — draws a
faint broken-image marker.

> **Wikimedia Commons:** an article URL (`…/wiki/File:…`) is a page, not an image; use
> `https://commons.wikimedia.org/wiki/Special:FilePath/<FileName>`.

## Sequence alignment

**File → Load Alignment (FASTA)…** draws a multiple sequence alignment **beside the tree**:
each row joins the tip of the same name as a track of coloured residue cells. Saved as
phyloXML, the tree **embeds the alignment** (on each tip's molecular sequence). A tree that
carries aligned sequences opens with the track off (tick **Sequence Alignment**), unless it
was saved with the track showing. A **Nexus** file with a tree and a
`CHARACTERS` or `DATA` matrix (MrBayes, PAUP\*, …) carries its alignment the same way —
interleaved matrices, `MATCHCHAR` (`.`), `[ ]` comments, and names differing only in case or
`_` versus space are handled.

- **Colouring** follows the residue: Zappo-style for amino acids, A/C/G/T-U for
  nucleotides (auto-detected). Wide enough columns show the **letter**; a run of gaps is
  one faint line.
- A **scrollbar** below pans the columns while the tree stays put; **faint lines** mark
  the alignment's real ends, and a **column ruler** shows 1-based column numbers.

### Hovering a residue

| line | what it means |
| --- | --- |
| **Alignment column** | the 1-based column of the *alignment* — what the ruler shows |
| **Residue *n* of this sequence** | the residue's own number in the ungapped sequence |
| **`L` – Leucine** | the letter and its name (for DNA/RNA the base: `G` – Guanine) |
| *aliphatic (hydrophobic)* | the physico-chemical class — the grouping the cell is coloured by |
| **Hydropathy (Kyte–Doolittle)** | +4.5 (isoleucine) to −4.5 (arginine) |

The **residue number** is the position in the ungapped sequence, so it maps onto the
protein or gene itself. Nucleotides get the base and purine/pyrimidine but no hydropathy,
nor do `B`, `X` and `Z`. Kyte & Doolittle (1982) is cited under **Help →
References**.

The **Sequence Alignment** checkbox (*Display Data*; shown only for a tree with aligned
sequences) is **per tab**; **Settings → Overlays** has it too, with the
**Alignment column width** (remembered). Loading is undoable, and the track renders in
every export. It is drawn in the rectangular **root-left** layout. Demo: **Alignment next
to Tree**.

### Conservation and consensus

A band under the alignment shows each column's conservation, with its **consensus
residue** (most common non-gap residue) beneath once columns are wide enough; off under
**Settings → Overlays → Conservation track**. It is scored over all the
tips of the tree shown: entering a sub-tree re-scores it, collapsing a clade does not. It
labels itself with its measure and count, in exports too: `Consensus identity (n = 6)`, or
`Consensus identity (n = 6, 3 in collapsed clades)`.

**Settings → Overlays → Conservation measure**:

- **Consensus identity** — the fraction of rows with the consensus residue; easiest to
  state in a caption.
- **Information content** — the sequence-logo measure, `(log2(K) − H) / log2(K)` (*H* the
  Shannon entropy of the residues present, *K* 4 or 20), scaled by the non-gap fraction.
  It ranks a column split two ways above one split four ways, where identity ties them.
- **Sequence logo** — the information content as a stack of letters, each letter's height
  its share, the most frequent on top, coloured like the cells. A conserved but half-gapped
  column is drawn at *full* conservation and *half* height; an all-gap column draws nothing;
  letters under half a pixel are left out. The consensus row is dropped — the top letter is
  the consensus.

The first two run from 0 to 1 and count gaps against a column (half gaps caps it at 0.5).
Upper and lower case are one residue; a short row counts as gapped past its end; ties go
alphabetically; ambiguity codes (N, X, B, Z…) are ordinary residues. These measures work on
nucleotides too; they are not the amino-acid property conservation score of Livingstone &
Barton (1993). Definitions and citations: **Help → References**.

## Genome regions (the gene track)

A tree whose tips are genomes can carry a region of each genome, and Archaeopteryx draws
it beside the tip as a row of gene arrows. Such a tree opens with the track shown; the
**Genome Regions** checkbox (Display Data) switches it off and on. The checkbox is offered
only when some tip carries two located genes or more: a gene-family tree whose tips each
say where their one gene lies is not a tree of genomes.

**What the file holds.** Nothing beyond phyloXML: each gene is a `<sequence>` of its tip
with a `<location>` written `contig:start-end(strand)` — positions 1-based and inclusive,
the strand `+` or `-`, split at the last colon, for example `NC_003317.1:1055720-1057636(-)`
— and its family as an `<annotation ref="namespace:family">`. A located sequence *without*
a strand is the record of the contig itself and tells the track where the contig ends.
A location in any other form is left alone. When a tip's genes lie on several contigs, the
contig with the most genes is drawn.

**How the rows are drawn.** Each gene is an arrow pointing along its strand, to one scale
for the whole tree (with its own bar, root at the left). One gene family is the **anchor**:
its gene stands at the same place in every row, pointing right — a row whose anchor gene is
on the minus strand is mirrored — so gene order compares across genomes. By default it is
the family found exactly once in the most genomes, at least half of them; a row with no
anchor gene, or two, is left-aligned. Families in two genomes or more take the palette (in
the order of their names, dealt on the whole tree); a family in one genome only is grey, a
gene without a family lighter grey. A bar marks a contig's end; overlapping genes take two
lanes. A row is drawn where its tip's name is: where **Auto-hide Labels** leaves a name
out, and under a collapsed clade, there is no row.

All five layouts draw it; in circular and unrooted the rows ride the spokes (with radial
labels, as the domain architectures do), and the gene names on the arrows and the scale
bar are drawn with the root at the left only.

**Reading a gene.** Hover an arrow for its name, product, family, location, length and
accession. A click opens the gene's entry: the page its accession opens in Display Node
Data (see "Viewing and editing node data") — the BV-BRC feature page for a `fig|…` id
whose source is BV-BRC or PATRIC, NCBI for a GenBank or RefSeq accession, UniProt for a
UniProt one. An accession whose source is missing or unknown opens nothing.

**Settings → Layout → Genome Regions (per tree):**

| Setting | What it does |
|---|---|
| **Gene names** | *On the genes* (a symbol is written on an arrow wide enough for it), *In a legend* (the shared families in a legend, each with its commonest product and the number of genomes carrying it), or *None* |
| **Anchor gene** | *Auto*, any family that occurs once in two genomes or more, or *None* (every row left-aligned) |
| **Gene families from** | which annotation prefix names the family, when the genes carry more than one (for example `pgfam` and `plfam`); the colours and the anchor follow it |
| **Gene track width** | *Narrower* / *Wider* |

The anchor, the family prefix and the naming are saved with the figure; Reset to Defaults
returns them to automatic. Demo pair: `genome-regions.xml` and its twin
`genome-regions-none.xml` (not offered the track).

## Broken (truncated) long branches

**Settings → Layout → Break Long Branches** draws a branch far longer than the rest — a
distant outgroup, a fast lineage — **shortened, with a break glyph** (`─//─`), and
re-derives the depth scale so the rest of the tree reclaims the width. Display only: the
branch length is unchanged and still shown as its label. A branch is *long* above **8×
the median** positive branch length, so a near-clock tree shows no breaks. It works in every phylogram
layout — rectangular (unaligned and aligned; in aligned the tip still meets the label
column), circular and unrooted (the spoke is shortened, the glyph rides it). In the
rectangular and circular layouts the **scale bar** stays, sized to the unbroken scale,
while the **axis** and **grid lines** are hidden. Demo: **Break Long Branches**.

## Tanglegrams

A **tanglegram** links two trees' matching tips to show how congruent they are (gene vs.
species tree, host vs. parasite, two methods). With two trees open, **Analysis → Create
Tanglegram…**, choose them and what links each tree's tips (node name, a taxonomy field or
the sequence name; or an association file where the two trees name their tips differently); it
opens in its own window, the second tree mirrored, reporting the **crossing** connectors
and a normalised **entanglement** score.

**Click a clade's vertical bar** to flip it (a topology-preserving rotation), or
**Auto-untangle** both trees; both are undoable. **Colour** recolours the connectors:
uniform, **Crossings** (in red), or by a tip attribute with a legend. **Export…** writes
**PDF**, **SVG**, **EPS** or **PNG**.

**Auto-untangle** is a barycentre heuristic: each clade's children are ordered by the mean
position of the tips they link to in the other tree, alternating between trees until
stable, with random restarts, keeping the fewest crossings (it never adds any).

- Sugiyama K, Tagawa S, Toda M (1981): "Methods for visual understanding of hierarchical
  system structures", *IEEE Transactions on Systems, Man, and Cybernetics* 11(2):109–125.
- Scornavacca C, Zickmann F, Huson DH (2011): "Tanglegrams for rooted phylogenetic trees
  and networks", *Bioinformatics* 27(13):i248–i256.

**Entanglement** is in [0, 1]: **0** when the leaf orders agree, **1** when fully reversed.
Two connectors cross exactly when their tips are in opposite order in the two trees, so
crossings are discordant pairs — the Kendall-τ distance — divided by *n*(*n*−1)/2 to compare
trees of different sizes. It is not the leaf-position-based *entanglement* of dendextend
(Galili 2015).

- Kendall MG (1938): "A New Measure of Rank Correlation", *Biometrika* 30(1–2):81–93.
- Galili T (2015): "dendextend: an R package for visualizing, adjusting and comparing
  trees of hierarchical clustering", *Bioinformatics* 31(22):3718–3720.

---

## Rendering figures from the command line

`aptx_render` draws a tree to a file without opening Archaeopteryx, with the **same
renderer and exporters** as the window — for a folder of trees, a figure that must follow
its data, or a reproducible methods section.

### Running it

`aptx_render` is in `forester.jar` (see [Run from the jar](#run-from-the-jar)):

```
java -cp forester.jar org.forester.application.aptx_render  tree.xml  figure.pdf
alias aptx_render='java -cp /path/to/forester.jar org.forester.application.aptx_render'
```

With no options it draws the tree as Archaeopteryx would on opening it. `-help` lists the options.

### The output format is the file extension

| you write | you get |
| --- | --- |
| `figure.pdf` | vector PDF — the usual choice for a manuscript |
| `figure.svg` | vector SVG — for editing in Illustrator or Inkscape |
| `figure.eps` | vector EPS — for journals that ask for it |
| `figure.png` | raster PNG, with the true DPI recorded in the file |
| `figure.jpg` | raster JPEG (lossy; PNG is better for line art) |
| `figure.tiff` | raster TIFF |

Vector text is drawn as outlines, so no fonts are needed to view it. An unknown extension
is refused.

### Options

| option | what it does |
| --- | --- |
| `-size=<W>x<H><unit>` | figure size — `170x120mm`, `8x6in`, `1200x900px`. Default `180x130mm` |
| `-dpi=<n>` | dots per inch, default `300` |
| `-style=<s>` | `rectangular`, `circular` or `unrooted`. Default: the layout of the [figure saved with the tree](#the-figure-saved-with-the-tree), else `rectangular` |
| `-labels=<d>` | in `circular` and `unrooted`: `radial` (default — names ride the spoke) or `horizontal` |
| `-phylogram` | draw branch lengths to scale |
| `-cladogram` | ignore branch lengths |
| `-support` | show confidence / support values |
| `-bl` | show branch-length values |
| `-color=<ref>` | colour tips by a metadata field, e.g. `data:host` |
| `-color=none` | no colouring and no colour legend, whatever the saved figure says |
| `-nofigure` | ignore the [figure saved with the tree](#the-figure-saved-with-the-tree): documented defaults and these options only |
| `-help` | the option list |

Without `-phylogram` or `-cladogram`, a tree with branch lengths is drawn as a phylogram.
`-color` takes a metadata field's reference (`data:host`, `beast:rate`, `beast:region`, …); one the
tree lacks stops the render with the list of those it has. In a rectangular figure the
legend gets a column at the right where that leaves the tree room (drawn smaller on a small
page, down to 6 pt); else a band across the bottom of the page; else the room above the
tree, when it fits there.

### Size and DPI

**The figure is laid out at its physical size.** With `mm` or `in` the size sets the page
and `-dpi` only the pixels of a raster file; with `px`, `-dpi` sets the page
(`-size=1000x1000px -dpi=300` is 3.3 inches across), and `aptx_render` says so when that page
is smaller than the default; `-dpi=72` lays a pixel size out like a window of that size.
Journal columns: `-size=85x110mm` single, `-size=170x120mm` double. Labels too dense for the
page are drawn smaller, down to 6 pt, then hidden, and `aptx_render` says so.

### Examples

```
# a double-column PDF with support values
aptx_render -size=170x120mm -support  tree.xml  figure.pdf

# a circular figure, coloured by a metadata field, as editable SVG
aptx_render -style=circular -size=250x250mm -color=data:host  tree.xml  figure.svg

# a single-column PNG at 600 dpi
aptx_render -size=85x110mm -dpi=600  tree.xml  figure.png

# every tree in a folder
for t in trees/*.xml; do
    aptx_render -size=170x120mm "$t" "figures/$(basename "${t%.xml}").pdf"
done
```

### The same command gives the same figure

The render starts from documented defaults, the figure saved with the tree and your
options — **never** from what you last set in the window — and draws in the bundled font,
Source Sans 3, so one command gives the same figure on any machine. Your saved settings
are neither read nor changed.

### It needs a display, even though no window appears

Drawing a tree builds the control panel off-screen. On a desktop that just works; on a
headless server (a cluster node, a CI runner) use a virtual display:

```
xvfb-run -a java -cp forester.jar org.forester.application.aptx_render \
         tree.xml figure.pdf
```

(`xvfb-run` is in the `xvfb` package on Debian / Ubuntu.)

### The figure saved with the tree

A phyloXML file saved from the window carries the figure you composed: the layout and its
orientation, phylogram or cladogram, Color by and Size by, ancestral pies, clade marks,
annotation columns, the fields in the labels and the Display switches. `aptx_render`
applies it as the window does on opening, and a report line says what it applied:

```
Saved figure: layout unrooted, Color by vipr:Host, 1 clade level (a flag given wins; -nofigure ignores it)
```

An option you give wins over the figure (`-support` and `-bl` only switch values on).
With neither `-color` nor a saved figure, the tips are coloured by a field the program picks,
as in the window.

---

## Embedding the viewer in another Java program

A Swing program can show Archaeopteryx inside one of its own windows (contributed by Koen
van der Heide). Put `forester.jar` on the class path (Java 21 or newer) and ask for a
viewer:

```java
MainFrameApplication viewer =
    MainFrameApplication.createEmbeddedInstance(phylogenies, new Configuration(), "My trees");
frame.setJMenuBar(viewer.getJMenuBar());   // the viewer's menus, in your window
frame.getContentPane().add(viewer);        // the viewer is a JPanel
...
viewer.end();                              // when you close it
```

`phylogenies` is an array of `org.forester.phylogeny.Phylogeny`, one tab each (it may be
empty); the last argument names a tab whose tree has neither a name nor an identifier.
The call may come from any thread; the viewer is built on the event thread. The trees are
fitted once your window has laid the panel out.

An embedded viewer installs no look and feel (the canvas is light, the theme toggle
absent), never ends the JVM (no **Exit**; a fatal error is logged), and neither reads nor
writes the application's saved settings, directories, recent files or theme. It does
register its fonts (Source Sans 3, Liberation Sans, Noto Sans) in your JVM when
`Configuration` loads, so your program can use them too.

`end()` closes the viewer at once, without asking about unsaved edits, together with the windows it opened (Settings, a report, the clock
plot); work that finishes afterwards changes nothing. A modal dialog that your window
owns stays until the user dismisses it. After `end()`, remove the panel and the menu bar,
or dispose their window. `isClosed()` tells whether a viewer has ended.

**`Archaeopteryx.createApplication(...)`** opens a standalone window and returns the viewer
panel inside it: `dispose()` on it closes the window; for the window itself (title, size,
position), take `SwingUtilities.getWindowAncestor(viewer)`.

---

## Other settings

The remaining switches, by **Settings** tab (each with a tooltip):

| tab | settings |
| --- | --- |
| **Layout** | **Tip label angle** (root at top or bottom); **Lined Up / Non-Lined Up Cladogram**; **Reverse Tip Order** (rectangular); **Domain glow** |
| **Labels & Colors** | **Internal label placement** (above the branch, or right of the node); **Italic Scientific Taxonomic Names**; **Confidence Standard Deviations**; **Tip Labels Below Columns** (root at top or bottom, with metadata columns); **Colorize Labels Same as Parent Branch** |
| **Overlays** | **Scale Grid Lines** and **Scale Axis** (phylograms); **Zebra Stripes** (every other tip row shaded); **Internal Taxonomy Key** (a legend of the internal nodes' taxa); the tree's name and the **Overview** miniature, and its corner |
| **Fonts, Nodes and Branches** | node shapes and fill for tips, internal nodes and nodes with styles; **Branch width** |

**Scale** (Settings, off by default) draws a **scale bar** for a phylogram, with its length
and the file's distance unit. In the window it stays at the bottom left however the tree is
zoomed or scrolled, on the background's colour once the tree is larger than the window.
Under a root-left tree it has a band of its own below the last row, in the window and in a
file. Switching it refits a tree seen whole and leaves a zoomed one alone. A tree with a time
axis shows no scale bar.

**Reset to Defaults…** (Settings) restores every display setting, the theme and the tree
colours.

## When something goes wrong

An installed Archaeopteryx has no console: unexpected errors go to
`~/.archaeopteryx/archaeopteryx.log` (**Help → Show Error Log**), and a quiet **⚠ error
logged** marker appears in the menu bar. **If you hit a bug, attach that file to your
report.** A repeating failure is written once and counted; an out-of-memory entry also
records how full the heap was and what each open tab held.

## This repository

This is the **home** of Archaeopteryx: the website (`docs/`, on GitHub Pages), this
documentation, the citation metadata and the releases. The **source code** is in
[`forester`](https://github.com/cmzmasek/forester), the Java library and command-line
toolkit of which Archaeopteryx is the interactive front end; the release workflow here
builds the installers from a pinned `forester` tag. The **online version**,
[Archaeopteryx.js](https://cmzmasek.github.io/archaeopteryx-js/), is a separate
implementation ([`archaeopteryx-js`](https://github.com/cmzmasek/archaeopteryx-js)) kept in
step on what a shared tree depends on (formats, "Color by", node data).

## Citing

A dedicated publication is in preparation. Until then, use the **Cite this repository**
button (backed by [`CITATION.cff`](CITATION.cff)); once a release is archived on Zenodo,
its DOI provides a stable, versioned citation.

## License

GPL-3.0 — free and open source. © Christian M. Zmasek.
