# Composition Gallery

Proven visual compositions organized by what they encode. Each entry explains the visual channels used, when the composition works, when it fails, and key implementation notes for ExtendScript.

Read `references/decision-framework.md` first to determine which dimensions and channels you need.

## Table of Contents

1. Sankey / Band Diagram — flow + volume
2. Layered Architecture — hierarchy + grouping + sequence
3. Flowchart — sequence + decisions
4. Bubble Network — relationships + node magnitude
5. Small Multiples — comparison across a dimension
6. Slope Chart — change between two states
7. Matrix / Heatmap — two categorical dims + one quantitative
8. Shape Progression — data state transformation
9. Timeline — sequence + duration
10. Treemap — hierarchy + proportional size
11. Multi-Series Line Chart — trends + spread/gap between series

---

## 1. Sankey / Band Diagram

**Encodes:** flow direction (connection), volume (band width), splits/merges (branching geometry)

**Visual channels:** Width = volume. Spatial left→right = sequence. Branching = data splitting.

**When it works:** When volume differences are the primary story. The 70/30 split in a data pipeline is VISIBLE — you see one band is much wider. Minimum width ratio ~2:1 for the split to read clearly.

**When it fails:** When volumes are nearly equal (e.g., 48/52 split — bands look the same width). When there are more than 3-4 parallel paths (bands overlap and become unreadable). When the diagram needs to show feedback loops (bands flow one direction only).

**Key implementation:**
```javascript
// Band as a filled polygon (trapezoid for narrowing)
// x1,y1 = left edge top; x2,y2 = right edge top
// bandW1 = width at left; bandW2 = width at right
function drawBand(doc, x1, y1, x2, y2, bandW1, bandW2, color) {
    var band = doc.pathItems.add();
    band.setEntirePath([
        [x1, y1 + bandW1/2],
        [x2, y2 + bandW2/2],
        [x2, y2 - bandW2/2],
        [x1, y1 - bandW1/2]
    ]);
    band.closed = true;
    band.fillColor = color;
    band.stroked = false;
    band.opacity = 80;
    return band;
}

// Split: one band divides into two
// Draw a polygon from the single band's right edge to
// each child band's left edge. The width ratio IS the data.
```

**Design notes:**
- Band width directly proportional to data volume. 2M/day = 28pt, 1.2M/day = 17pt.
- Labels ON the band (if wide enough) or immediately adjacent
- Use opacity 70-85% so overlapping regions remain readable
- Narrowing bands show filtering/reduction — the visual change IS the data story

---

## 2. Layered Architecture

**Encodes:** hierarchy/containment (spatial layers), grouping (proximity + background), flow between layers (connectors)

**Visual channels:** Vertical position = hierarchy level. Background regions = grouping. Connectors = data flow.

**When it works:** When the primary story is "what talks to what" across architectural layers. Clear when there are 3-5 distinct layers with 2-4 components per layer.

**When it fails:** When trying to also encode volume, cost, or other quantitative dimensions — the box-and-arrow structure doesn't support those channels without bolting on extra encodings that clutter the layout.

**Key implementation:**
```javascript
// Layer background
var layerBg = doc.pathItems.rectangle(layerTop, margin, contentWidth, layerHeight);
layerBg.fillColor = rgb(243, 244, 246); // gray-100
layerBg.stroked = false;
layerBg.zOrder(ZOrderMethod.SENDTOBACK);

// Layer label (left margin)
var label = doc.textFrames.add();
label.contents = 'SERVICES';
label.textRange.characterAttributes.size = 10;
label.textRange.characterAttributes.tracking = 100;
// Position at left edge of layer background
```

**Design notes:**
- Layer backgrounds: subtle tints, never saturated. gray-100 or blue-50.
- Layer labels: small caps, 10pt, tracking 100, positioned in left margin
- Components within a layer: evenly spaced, identical size
- Use bus/rail pattern for many-to-many connections between layers (single horizontal bus with vertical stubs)

---

## 3. Flowchart

**Encodes:** sequence (spatial position), decisions/branching (diamond shapes + labeled branches), process steps (rectangles)

**Visual channels:** Position = sequence. Shape = node type (diamond=decision, rounded rect=process, ellipse=terminal). Connection = flow.

**When it works:** When the primary story is a PROCESS with decision points. Clear when there are 5-15 steps with 1-3 decision branches.

**When it fails:** When there are no meaningful decisions — a linear pipeline drawn as a flowchart adds nothing over a simple sequence. When the process has many parallel paths or complex merges.

**Key implementation:**
```javascript
// Diamond for decision node
function drawDiamond(doc, cx, cy, w, h) {
    var d = doc.pathItems.add();
    d.setEntirePath([
        [cx, cy + h/2],
        [cx + w/2, cy],
        [cx, cy - h/2],
        [cx - w/2, cy]
    ]);
    d.closed = true;
    return d;
}
// Branch labels: "Yes" / "No" at 11pt medium,
// positioned 6-8pt from the branch line
```

**Design notes:**
- Branch labels must be UNAMBIGUOUS — "Yes" clearly adjacent to its branch
- Merge points: use a single node where branches reconverge
- Maximum 2 branches per decision (if more, it's not really a binary decision)
- Keep branch columns narrow — wide branches create dead space in the middle

---

## 4. Bubble Network

**Encodes:** relationships (connections), node magnitude (circle area), optionally edge magnitude (line width)

**Visual channels:** Area = quantitative dimension (cost, users, etc.). Line width = throughput or strength. Spatial position = grouping.

**When it works:** When node sizes vary dramatically (10:1+ ratio) AND the diagram is large enough for the circles to be meaningfully different sizes. Best for 5-15 nodes.

**When it FAILS (common):** When the size ratio is small (3:1 or less) — circles look similar. When circles are small in absolute terms (under 15px radius) — area differences become invisible. When line width is also encoding data — two simultaneous magnitude channels overwhelm the viewer.

LESSON FROM TESTING: In a data pipeline diagram at typical screen width (~1400px), circles representing $200/mo vs $2,000/mo had radii of ~2px vs ~7px. The encoding was invisible. **Use length-based encoding instead when the diagram is compact.**

**Key implementation:**
```javascript
// Radius from value: area proportional to data
// scale factor must produce visible differences
var radius = Math.sqrt(value / scaleFactor);
// Verify: Math.sqrt(maxValue/scaleFactor) / Math.sqrt(minValue/scaleFactor) > 2
// If not, increase scaleFactor or switch to length encoding

var circle = doc.pathItems.ellipse(
    cy + radius, cx - radius, radius * 2, radius * 2
);
```

**Design notes:**
- ALWAYS verify the radius ratio before committing to this composition
- Label nodes OUTSIDE circles (not inside — small circles can't contain text)
- Consider using a legend showing 2-3 reference circle sizes
- Line width encoding works only with 3:1+ ratio and if the line itself is substantial (minimum 1pt for thin, 4pt+ for thick)

---

## 5. Small Multiples

**Encodes:** comparison across a categorical dimension (same visual repeated for each category)

**Visual channels:** Spatial grid = categories. Each cell uses identical internal channels (allowing direct comparison).

**When it works:** When you want to compare the same structure across 3-8 instances. Each multiple must be complex enough to justify its own panel, but simple enough to parse quickly.

**When it fails:** When the differences between panels are subtle (viewer can't spot them). When there are more than ~8 panels (too many to compare). When the internal structure varies between panels (comparison becomes impossible).

**Key implementation:**
```javascript
// Grid layout for N multiples
var cols = Math.ceil(Math.sqrt(n));
var rows = Math.ceil(n / cols);
var cellW = (artboardW - 2 * margin - (cols-1) * gap) / cols;
var cellH = (artboardH - titleH - 2 * margin - (rows-1) * gap) / rows;

for (var i = 0; i < n; i++) {
    var col = i % cols;
    var row = Math.floor(i / cols);
    var cellX = margin + col * (cellW + gap);
    var cellY = artboardH - titleH - margin - row * (cellH + gap);
    // Draw identical structure in each cell at (cellX, cellY)
}
```

**Design notes:**
- ALL panels must share identical scales, axes, and visual mappings
- Label each panel clearly (category name at top)
- Use a shared legend, not per-panel legends
- Spatial alignment is everything — misaligned panels destroy comparability

---

## 6. Slope Chart

**Encodes:** change between two states (angle of connecting line), magnitude at each state (position)

**Visual channels:** Position on aligned scales = value. Slope/angle of connecting line = direction and magnitude of change. Color = category.

**When it works:** When the story is "what changed between before and after" across multiple items. 5-15 items work well. Crossing lines highlight rank changes.

**When it fails:** When there are too many lines (>15 — becomes spaghetti). When most lines are parallel (no interesting changes to show).

**Key implementation:**
```javascript
// Two vertical axes
var leftX = margin + labelSpace;
var rightX = artboardW - margin - labelSpace;
var scaleTop = artboardH - titleH - margin;
var scaleBottom = margin;

function yForValue(val, min, max) {
    return scaleBottom + (val - min) / (max - min) * (scaleTop - scaleBottom);
}

// For each item: line from (leftX, yForValue(before)) to (rightX, yForValue(after))
// Color by category. Stroke width uniform (1-1.5pt).
// Label at left end (right-aligned) and right end (left-aligned)
```

---

## 7. Matrix / Heatmap

**Encodes:** two categorical dimensions (rows + columns) + one quantitative dimension (cell color intensity)

**Visual channels:** Spatial position = two categories. Color luminance = quantity. Text in cells = precise values.

**When it works:** When comparing many-to-many relationships between two categorical sets. Example: teams × skills, features × platforms, months × metrics.

**When it fails:** When the quantitative dimension needs precise reading (color luminance has low precision — use bar charts instead). When cells are too small for labels.

**Key implementation:**
```javascript
// Cell color interpolation
function lerpColor(val, min, max) {
    var t = (val - min) / (max - min); // 0-1
    // White (low) to blue-600 (high)
    return rgb(255 - t * (255-37), 255 - t * (255-99), 255 - t * (255-235));
}

// Grid with row/column headers
for (var r = 0; r < rows; r++) {
    for (var c = 0; c < cols; c++) {
        var cell = doc.pathItems.rectangle(
            startY - r * cellH, startX + c * cellW, cellW, cellH
        );
        cell.fillColor = lerpColor(data[r][c], dataMin, dataMax);
        cell.strokeColor = rgb(229, 231, 235); // gray-200
        cell.strokeWidth = 0.5;
    }
}
```

---

## 8. Shape Progression

**Encodes:** data state transformation (shape morphology), processing stages (left→right position)

**Visual channels:** Shape form = data organization state. Position = stage. Quantity of shapes = volume.

**When it works:** When the story is about how data TRANSFORMS through a pipeline — from raw/chaotic to structured/organized. The visual progression IS the message.

**When it fails:** When the data doesn't meaningfully change state (just moves between systems). When volume differences between tracks are small (both tracks look similar).

**Key implementation:**
```javascript
// Stage 1: Scattered dots (raw/chaotic)
for (var i = 0; i < count; i++) {
    var dot = doc.pathItems.ellipse(
        baseY + Math.random() * spread,
        baseX + Math.random() * spread,
        dotSize, dotSize
    );
}

// Stage 2: Organized rows (queued/buffered)
for (var r = 0; r < rows; r++) {
    for (var c = 0; c < cols; c++) {
        var dot = doc.pathItems.ellipse(
            baseY - r * spacing, baseX + c * spacing, dotSize, dotSize
        );
    }
}

// Stage 3: Rectangles in rows (filtered/structured)
// Stage 4: Perfect grid (indexed/stored)
// Stage 5: Bar chart shapes (aggregated/served)
```

**Design notes:**
- Use MORE shapes for higher-volume tracks (visual density = data volume)
- Each stage's shape should be obviously different from its neighbors
- Label data states below shapes (Raw, Queued, Filtered, Indexed, Aggregated)
- Thin connectors between stages (the shapes themselves are the story, not the lines)

---

## 9. Timeline

**Encodes:** sequence (left→right position), optionally duration (segment width), events (labeled markers)

**Visual channels:** Horizontal position = time. Marker = event. Width of segment = duration. Vertical offset = category (for multiple tracks).

**When it works:** When temporal sequence is the primary story. When events have meaningful duration differences.

**Key implementation:**
```javascript
// Horizontal spine
var spine = doc.pathItems.add();
spine.setEntirePath([[startX, spineY], [endX, spineY]]);
spine.strokeWidth = 1;
spine.strokeColor = rgb(156, 163, 175);

// Event markers: alternate above/below spine
for (var i = 0; i < events.length; i++) {
    var x = startX + (events[i].time - minTime) / (maxTime - minTime) * (endX - startX);
    var aboveBelow = (i % 2 === 0) ? 1 : -1;
    // Dot on spine
    var dot = doc.pathItems.ellipse(spineY + 3, x - 3, 6, 6);
    // Vertical connector
    var conn = doc.pathItems.add();
    conn.setEntirePath([[x, spineY], [x, spineY + aboveBelow * 40]]);
    // Event label
}
```

---

## 10. Treemap

**Encodes:** hierarchy (containment/nesting), proportional size (rectangle area)

**Visual channels:** Area = quantitative value. Nesting = hierarchy. Color = category.

**When it works:** When you need to show how a whole breaks into parts AND sub-parts simultaneously. Good for budgets, disk usage, organizational breakdown.

**When it fails:** When areas are near-equal (all rectangles look the same). When hierarchy is deep (>3 levels — nested rectangles become unreadable). When precise comparison matters (area is low-precision).

**Key implementation:**
- Treemap layout algorithms (squarified, strip, slice-and-dice) are complex
- For simple 2-level treemaps, manually calculate proportional rectangles
- Color by top-level category, luminance variation for depth
- Minimum cell size: 40×30pt (must fit a label)

---

## 11. Multi-Series Line Chart

**Encodes:** change over time (position along X), value (position along Y), series identity (color/weight), spread or gap between series (filled area between lines)

**Visual channels:** X position = time. Y position = quantitative value. Color = categorical series. Line weight = emphasis hierarchy. Filled area between lines = spread/premium/gap (the area IS the data — not decoration).

**When it works:** When 2-5 series share a time axis and the story is about their relative movement — convergence, divergence, crossovers, or gap changes. The area-fill technique is particularly powerful when the gap between two series IS the primary story (e.g., price premium, performance spread, yield curve).

**When it fails:** When there are more than 5-6 series (spaghetti). When series values are so close they overlap into a single visual band. When the interesting action is at a single point in time (use a bar chart instead).

**Key implementation:**
```javascript
// Multi-line: draw each series as a polyline
function drawDataLine(doc, data, color, weight, xFn, yFn) {
    var pts = [];
    for (var i = 0; i < data.length; i++) {
        pts.push([xFn(i), yFn(data[i])]);
    }
    var line = doc.pathItems.add();
    line.setEntirePath(pts);
    line.closed = false;
    line.stroked = true;
    line.filled = false;
    line.strokeWidth = weight;
    line.strokeColor = color;
    return line;
}

// Area fill between two series (the gap IS the encoding)
// Build polygon: series A forward, then series B backward
var gapPts = [];
for (var i = 0; i < N; i++) {
    gapPts.push([xFn(i), yFn(seriesA[i])]);
}
for (var i = N - 1; i >= 0; i--) {
    gapPts.push([xFn(i), yFn(seriesB[i])]);
}
var gapArea = doc.pathItems.add();
gapArea.setEntirePath(gapPts);
gapArea.closed = true;
gapArea.fillColor = gapColor;
gapArea.opacity = 50;
gapArea.stroked = false;
```

**Design notes:**
- **Direct labels** at line endpoints — never use a separate legend. Right-align labels at chart's right edge.
- **Line weight hierarchy:** Primary story lines 2-2.5pt, secondary 1-1.5pt. The viewer's eye follows the thickest line first.
- **Area fill:** Use 40-60% opacity so grid lines and secondary series remain visible through the fill. Tint the fill color toward the series the gap is "about" (e.g., blue-100 fill for the gap above a blue Robusta line).
- **Annotations:** Mark structural moments (crossovers, inflection points, extrema) with small dots (4-6pt ellipse) + text. Earn every annotation — if it doesn't highlight a structural break, remove it.
- **Label collision:** When series converge (end values within ~10% of each other), labels overlap. See "Label Collision Avoidance" in General Implementation Notes below.
- **Color grouping:** If series form natural groups (e.g., 3 Arabica coffees vs 1 Robusta), use a monochromatic family for the group (grays) and a distinct hue for the outlier (blue). Color grouping IS data encoding.
- **Grid lines:** Horizontal only, 0.5pt, light gray (229,231,235). No vertical gridlines — the X axis tick marks are sufficient.

---

## General Implementation Notes

### Auto-size artboard to content
After placing all elements, resize the artboard to fit:
```javascript
var minX = Infinity, minY = Infinity, maxX = -Infinity, maxY = -Infinity;
for (var i = 0; i < doc.pageItems.length; i++) {
    var b = doc.pageItems[i].visibleBounds;
    if (b[0] < minX) minX = b[0];
    if (b[1] > maxY) maxY = b[1];
    if (b[2] > maxX) maxX = b[2];
    if (b[3] < minY) minY = b[3];
}
var pad = 30;
doc.artboards[0].artboardRect = [minX - pad, maxY + pad, maxX + pad, minY - pad];
```

### Text placement priority
When a script creates both text frames and path items, create ALL text frames FIRST, then path items. This avoids MRAP errors (Error 1200) in Illustrator's ExtendScript engine. If you must interleave, batch text creation in groups of 5-10 before switching to paths.

### Label collision avoidance
When data points or line endpoints converge, their labels will overlap. This is especially common in multi-series line charts where series cluster together at the end.

**Manual stacking technique:**
```javascript
// When end values are too close for direct placement (within ~30pts of each other),
// stack labels at fixed intervals from an anchor point above/below the cluster.
var clusterTop = yForValue(maxEndValue) + 15; // anchor above the cluster
var labelSpacing = 14; // pts between label baselines

for (var i = 0; i < sortedSeries.length; i++) {
    var label = doc.textFrames.add();
    label.contents = seriesName + '  ' + endValue;
    label.left = chartRight + 10;
    label.top = clusterTop - (i * labelSpacing);
    label.textRange.characterAttributes.fillColor = seriesColor;
    // Color connects label to its line — no leader lines needed
}
// Outlier series far from the cluster: label at actual data position
outlierLabel.top = yForValue(outlierEndValue) + 5;
```

**Rules:**
- If end values are within 30pts of each other vertically, stack them
- Label color MUST match line color — this is what connects them visually
- Include the end value in the label text (e.g., "Colombian Milds  382¢") so the label does double duty
- Sort stacked labels in the same order as the data (highest value at top)
- Series that are visually isolated from the cluster can use direct placement at their data point

### Monochromatic as default
Unless color encodes a data dimension, default to monochromatic (grays + one accent hue). Color that doesn't encode data is decoration — it reduces data-ink ratio.