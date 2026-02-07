# Illustrator ExtendScript API Reference

Complete reference for diagram-relevant ExtendScript APIs.

## Table of Contents

1. Execution Methods (CRITICAL — read first)
2. Documents and Artboards
3. Coordinate System
4. Colors
5. Shapes (Path Items)
6. Text Frames
7. Grouping
8. Layers
9. Transform and Position
10. Export and Save
11. Reading Document Structure
12. Utility Patterns
13. Known Errors and Fixes

---

## 1. Execution Methods

### Preferred: JSX File Execution

Write the complete script to a `.jsx` file, then execute via AppleScript. This avoids ALL string escaping issues and timeout problems.

**Step 1 — Write JSX file** (use the Write tool):
```javascript
// /sessions/eloquent-zen-bohr/my_diagram.jsx
var doc = app.documents.add(DocumentColorSpace.RGB, 900, 400);
// ... full script ...
var opts = new ExportOptionsPNG24();
opts.antiAliasing = true; opts.transparency = false;
opts.artBoardClipping = true; opts.horizontalScale = 200; opts.verticalScale = 200;
doc.exportFile(new File('~/Desktop/my_diagram.png'), ExportType.PNG24, opts);
'OK';
```

**Step 2 — Copy to Mac Desktop** (JSX file must be on the Mac filesystem):
```bash
cp /sessions/eloquent-zen-bohr/my_diagram.jsx /sessions/eloquent-zen-bohr/mnt/darcyburner/Desktop/my_diagram.jsx
```

**Step 3 — Execute via osascript**:
```applescript
tell application "Adobe Illustrator"
    do javascript file (POSIX file "/Users/darcyburner/Desktop/my_diagram.jsx" as string)
end tell
```

**Step 4 — View the export**:
Read `/sessions/eloquent-zen-bohr/mnt/darcyburner/Desktop/my_diagram.png` with the Read tool.

**Why this works better than inline:**
- No AppleScript string escaping needed (no `\"`, no `\\n` issues)
- Unicode characters work directly in JSX files (`\u2014`, `\u00D7`, etc.)
- No 30-second osascript timeout for long scripts
- Full script is visible and editable as a file

### Fallback: Inline AppleScript (for short operations only)

For quick reads or single operations (< 10 lines):
```applescript
tell application "Adobe Illustrator"
    do javascript "var doc = app.activeDocument; doc.textFrames.length;"
end tell
```
Escape double quotes with `\"`. Use `\\n` for newlines inside JSX strings. Avoid Unicode — use ASCII alternatives.

### Before Execution: Close Stale Documents

Always close any leftover documents before creating a new diagram. **Prefer the inline JS approach** — it cleans up more reliably than AppleScript close:
```applescript
tell application "Adobe Illustrator"
    do javascript "while(app.documents.length>0){app.documents[0].close(SaveOptions.DONOTSAVECHANGES);}"
end tell
```
Wait 2-3 seconds after closing before executing a new script (`sleep 2` in bash).

Fallback (AppleScript close, if the above fails):
```applescript
tell application "Adobe Illustrator"
    repeat while (count of documents) > 0
        close document 1 saving no
    end repeat
end tell
```

---

## 2. Documents and Artboards

```javascript
// Create new document (RGB, 1200×800pt)
var doc = app.documents.add(DocumentColorSpace.RGB, 1200, 800);

// Access active document
var doc = app.activeDocument;

// Close without saving
doc.close(SaveOptions.DONOTSAVECHANGES);

// Artboard properties
doc.artboards[0].name = 'Diagram';
doc.artboards[0].artboardRect; // [left, top, right, bottom]

// Add artboard
doc.artboards.add([0, 800, 1200, 0]); // [left, top, right, bottom]
```

## 3. Coordinate System

- Origin: bottom-left of artboard
- X: increases rightward
- Y: increases upward
- All units in points (72pt = 1 inch)
- `rectangle(top, left, width, height)`: `top` is Y of the top edge

For an 800pt-tall artboard:
- Top of artboard = Y 800
- Bottom = Y 0
- To place a box at visual row 1 (near top): top ≈ 750

## 4. Colors

```javascript
// RGB color helper
function rgb(r, g, b) {
    var c = new RGBColor();
    c.red = r; c.green = g; c.blue = b;
    return c;
}

// Apply to shape
shape.filled = true;
shape.fillColor = rgb(59, 130, 246);
shape.stroked = true;
shape.strokeColor = rgb(29, 78, 216);
shape.strokeWidth = 1.5;

// No fill/stroke
shape.filled = false;
shape.stroked = false;

// CMYK
var c = new CMYKColor();
c.cyan = 50; c.magenta = 0; c.yellow = 100; c.black = 0;

// Grayscale
var g = new GrayColor();
g.gray = 50; // 0=black, 100=white

// Stroke properties
shape.strokeCap = StrokeCap.ROUNDENDCAP;  // or BUTTENDCAP, PROJECTINGENDCAP
shape.strokeJoin = StrokeJoin.ROUNDENDJOIN; // or MITERENDJOIN, BEVELENDJOIN
shape.strokeDashes = [6, 3]; // dashed line pattern
```

## 5. Shapes (Path Items)

```javascript
// Rectangle
var rect = doc.pathItems.rectangle(top, left, width, height);

// Rounded rectangle
var rr = doc.pathItems.roundedRectangle(top, left, width, height, cornerRadiusX, cornerRadiusY);

// Ellipse / circle
var ellipse = doc.pathItems.ellipse(top, left, width, height);

// Polygon
var poly = doc.pathItems.polygon(centerX, centerY, radius, numSides);

// Star
var star = doc.pathItems.star(centerX, centerY, outerRadius, innerRadius, numPoints);

// Custom path (line, polyline)
var path = doc.pathItems.add();
path.setEntirePath([[x1, y1], [x2, y2], [x3, y3]]);
path.closed = false; // open path (line)
path.closed = true;  // closed path (polygon)

// Diamond (rotated square) via custom path
function drawDiamond(doc, cx, cy, w, h) {
    var d = doc.pathItems.add();
    d.setEntirePath([
        [cx, cy + h/2],    // top
        [cx + w/2, cy],    // right
        [cx, cy - h/2],    // bottom
        [cx - w/2, cy]     // left
    ]);
    d.closed = true;
    return d;
}

// Hexagon via custom path
function drawHexagon(doc, cx, cy, r) {
    var pts = [];
    for (var i = 0; i < 6; i++) {
        var angle = (i * 60 - 90) * Math.PI / 180;
        pts.push([cx + r * Math.cos(angle), cy + r * Math.sin(angle)]);
    }
    var hex = doc.pathItems.add();
    hex.setEntirePath(pts);
    hex.closed = true;
    return hex;
}
```

## 6. Text Frames

```javascript
// Create point text
var tf = doc.textFrames.add();
tf.contents = 'Hello';
tf.left = 100;
tf.top = 500;

// Character styling
var ca = tf.textRange.characterAttributes;
ca.size = 14;                           // font size in points
ca.fillColor = rgb(255, 255, 255);      // text color
ca.tracking = 0;                        // letter spacing
ca.baselineShift = 0;

// Set font by name
ca.textFont = app.textFonts.getByName('HelveticaNeue-Medium');
// Common font names:
//   HelveticaNeue, HelveticaNeue-Bold, HelveticaNeue-Medium, HelveticaNeue-Light
//   ArialMT, Arial-BoldMT
//   Myriad-Roman, MyriadPro-Regular, MyriadPro-Bold

// Paragraph styling
var pa = tf.paragraphs[0].paragraphAttributes;
pa.justification = Justification.CENTER; // LEFT, RIGHT, CENTER, FULLJUSTIFY

// Center text inside a box
function centerTextInBox(tf, boxLeft, boxTop, boxWidth, boxHeight) {
    tf.left = boxLeft + (boxWidth - tf.width) / 2;
    tf.top = boxTop - boxHeight/2 + tf.height/3;
}

// Area text (wrapping inside a shape)
var rect = doc.pathItems.rectangle(top, left, width, height);
var areaText = doc.textFrames.areaText(rect);
areaText.contents = 'This text wraps inside the rectangle';

// Style individual characters/words
tf.characters[0].characterAttributes.size = 20; // first character bigger
tf.words[0].characterAttributes.fillColor = rgb(255, 0, 0); // first word red
```

## 7. Grouping

```javascript
// Create group and move items into it
var group = doc.groupItems.add();
item1.move(group, ElementPlacement.PLACEATEND);
item2.move(group, ElementPlacement.PLACEATEND);
item3.move(group, ElementPlacement.PLACEATEND);

// Access group children
group.pageItems.length;
group.pageItems[0]; // first child
group.pathItems;     // only path items
group.textFrames;    // only text frames

// Group properties
group.name = 'NodeGroup';
group.opacity = 100;
group.left; group.top; group.width; group.height;

// Move group
group.translate(deltaX, deltaY);
```

## 8. Layers

```javascript
// Create layer
var layer = doc.layers.add();
layer.name = 'Connectors';

// Move item to layer
item.move(layer, ElementPlacement.PLACEATEND);

// Layer order
layer.zOrder(ZOrderMethod.BRINGTOFRONT);
layer.zOrder(ZOrderMethod.SENDTOBACK);

// Lock/hide layer
layer.locked = true;
layer.visible = false;
```

## 9. Transform and Position

```javascript
// Position (top-left of bounding box)
item.left = 100;
item.top = 500;
item.position = [100, 500]; // same thing

// Size
item.width = 200;
item.height = 60;

// Bounds
item.geometricBounds; // [left, top, right, bottom] — excludes stroke
item.visibleBounds;   // includes stroke width

// Center point of an item
var cx = item.left + item.width / 2;
var cy = item.top - item.height / 2;

// Move relative
item.translate(deltaX, deltaY);

// Rotation
item.rotate(45); // degrees, counterclockwise

// Scale
item.resize(150, 150); // percent width, percent height

// Z-order
item.zOrder(ZOrderMethod.BRINGTOFRONT);
item.zOrder(ZOrderMethod.SENDTOBACK);
```

## 10. Export and Save

```javascript
// Export PNG (2× resolution)
var opts = new ExportOptionsPNG24();
opts.antiAliasing = true;
opts.transparency = false;
opts.artBoardClipping = true;
opts.horizontalScale = 200;  // 2× for retina-quality preview
opts.verticalScale = 200;
doc.exportFile(new File('/path/to/output.png'), ExportType.PNG24, opts);

// Export SVG
var svgOpts = new ExportOptionsSVG();
svgOpts.embedAllFonts = true;
svgOpts.embedRasterImages = true;
svgOpts.fontType = SVGFontType.OUTLINEFONT;
doc.exportFile(new File('/path/to/output.svg'), ExportType.SVG, svgOpts);

// Save as .ai
doc.saveAs(new File('/path/to/output.ai'));

// Save as PDF
var pdfOpts = new PDFSaveOptions();
pdfOpts.compatibility = PDFCompatibility.ACROBAT5;
pdfOpts.preserveEditing = true;
doc.saveAs(new File('/path/to/output.pdf'), pdfOpts);
```

## 11. Reading Document Structure

```javascript
// Full document inventory
var doc = app.activeDocument;
var info = 'Document: ' + doc.name + '\\n';
info += 'Size: ' + doc.width + ' x ' + doc.height + '\\n';
info += 'Layers: ' + doc.layers.length + '\\n';
info += 'Path items: ' + doc.pathItems.length + '\\n';
info += 'Text frames: ' + doc.textFrames.length + '\\n';
info += 'Groups: ' + doc.groupItems.length + '\\n';

// List text frames
for (var i = 0; i < doc.textFrames.length; i++) {
    var tf = doc.textFrames[i];
    info += 'Text[' + i + ']: \"' + tf.contents + '\" at (' +
            Math.round(tf.left) + ', ' + Math.round(tf.top) +
            ') size=' + Math.round(tf.textRange.characterAttributes.size) + '\\n';
}

// List path items with bounds
for (var i = 0; i < doc.pathItems.length; i++) {
    var p = doc.pathItems[i];
    var b = p.geometricBounds;
    info += 'Path[' + i + ']: ' + Math.round(b[2]-b[0]) + 'x' +
            Math.round(b[1]-b[3]) + ' at (' + Math.round(b[0]) + ',' +
            Math.round(b[1]) + ') closed=' + p.closed + ' filled=' + p.filled + '\\n';
}

info; // return as string
```

## 12. Utility Patterns

### Labeled box (node)
```javascript
function drawNode(doc, x, y, w, h, fill, stroke, label, textColor, fontSize) {
    var rect = doc.pathItems.roundedRectangle(y + h, x, w, h, 6, 6);
    rect.fillColor = fill;
    rect.stroked = true;
    rect.strokeWidth = 1.5;
    rect.strokeColor = stroke;

    var tf = doc.textFrames.add();
    tf.contents = label;
    tf.textRange.characterAttributes.size = fontSize || 13;
    tf.textRange.characterAttributes.fillColor = textColor;
    try { tf.textRange.characterAttributes.textFont = app.textFonts.getByName('HelveticaNeue-Medium'); } catch(e) {}
    tf.left = x + (w - tf.width) / 2;
    tf.top = y + h/2 + tf.height/3;

    return { rect: rect, text: tf };
}
```

### Arrow connector
```javascript
function drawArrow(doc, x1, y1, x2, y2, color, weight) {
    var line = doc.pathItems.add();
    line.setEntirePath([[x1, y1], [x2, y2]]);
    line.closed = false;
    line.stroked = true;
    line.filled = false;
    line.strokeWidth = weight || 1.5;
    line.strokeColor = color;

    var a = Math.atan2(y2 - y1, x2 - x1);
    var sz = 8;
    var head = doc.pathItems.add();
    head.setEntirePath([
        [x2, y2],
        [x2 - sz * Math.cos(a - Math.PI/6), y2 - sz * Math.sin(a - Math.PI/6)],
        [x2 - sz * Math.cos(a + Math.PI/6), y2 - sz * Math.sin(a + Math.PI/6)]
    ]);
    head.closed = true;
    head.fillColor = color;
    head.stroked = false;

    return { line: line, head: head };
}
```

### Orthogonal (elbow) connector
```javascript
function drawElbow(doc, x1, y1, x2, y2, color, weight) {
    var midY = (y1 + y2) / 2;
    var path = doc.pathItems.add();
    path.setEntirePath([[x1, y1], [x1, midY], [x2, midY], [x2, y2]]);
    path.closed = false;
    path.stroked = true;
    path.filled = false;
    path.strokeWidth = weight || 1.5;
    path.strokeColor = color;
    return path;
}
```

### Background region (grouping box)
```javascript
function drawRegion(doc, x, y, w, h, label) {
    var bg = doc.pathItems.roundedRectangle(y + h, x, w, h, 4, 4);
    bg.fillColor = rgb(243, 244, 246); // gray-100
    bg.stroked = true;
    bg.strokeWidth = 0.5;
    bg.strokeColor = rgb(209, 213, 219); // gray-300
    bg.zOrder(ZOrderMethod.SENDTOBACK);

    if (label) {
        var tf = doc.textFrames.add();
        tf.contents = label;
        tf.textRange.characterAttributes.size = 10;
        tf.textRange.characterAttributes.fillColor = rgb(107, 114, 128); // gray-500
        try { tf.textRange.characterAttributes.textFont = app.textFonts.getByName('HelveticaNeue'); } catch(e) {}
        tf.left = x + 8;
        tf.top = y + h - 6;
    }

    return bg;
}
```

### Title
```javascript
function addTitle(doc, text, x, y) {
    var tf = doc.textFrames.add();
    tf.contents = text;
    tf.textRange.characterAttributes.size = 24;
    tf.textRange.characterAttributes.fillColor = rgb(31, 41, 55);
    try { tf.textRange.characterAttributes.textFont = app.textFonts.getByName('HelveticaNeue-Bold'); } catch(e) {}
    tf.left = x;
    tf.top = y;
    return tf;
}
```

### Auto-size artboard to content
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

## 13. Known Errors and Fixes

### MRAP Error (Error 1200, code 1346458189)

Illustrator internal error when setting `characterAttributes` on text frames. Common triggers:
- Too many open documents from previous failed scripts
- Setting text properties after creating many pathItems
- Document state corruption from partial script execution

**Prevention:** Structure scripts to create ALL text frames BEFORE pathItems:
```javascript
// GOOD: text first, then shapes
var title = doc.textFrames.add(); title.contents = 'Title';
var label1 = doc.textFrames.add(); label1.contents = 'Node 1';
var label2 = doc.textFrames.add(); label2.contents = 'Node 2';
// ... all text frames created ...
// NOW create shapes
var rect1 = doc.pathItems.rectangle(/*...*/);
var rect2 = doc.pathItems.rectangle(/*...*/);
```

**Recovery (escalating steps):**

**Step 1 — Inline JS close (preferred).** More reliable than AppleScript `close every document`:
```applescript
tell application "Adobe Illustrator"
    do javascript "while(app.documents.length>0){app.documents[0].close(SaveOptions.DONOTSAVECHANGES);}"
end tell
```
Wait 2-3 seconds (`sleep 2` in bash), then retry the script.

**Step 2 — Force-kill and restart (nuclear option).** If Step 1 doesn't resolve it, Illustrator's internal state is corrupted beyond document cleanup:
```applescript
do shell script "killall 'Adobe Illustrator'"
```
Wait 10-15 seconds for full shutdown, then relaunch:
```applescript
tell application "Adobe Illustrator"
    activate
end tell
```
Wait another 5-10 seconds for Illustrator to fully initialize before running the JSX script.

**Why inline JS close works better than AppleScript close:** The AppleScript `close document 1 saving no` command sometimes leaves internal document state that Illustrator hasn't fully released. The inline `do javascript` close runs inside Illustrator's JS engine and cleans up more thoroughly.

### osascript Timeout (30 seconds)

Inline `do javascript "..."` calls timeout at 30 seconds. Complex diagrams with 50+ elements always exceed this. **Fix:** Use the JSX file execution pattern (see Section 1).

### Unicode in AppleScript Strings

Characters like `\u2014` (em dash) inside `do javascript "..."` cause: `syntax error: Expected """ but found unknown token. (-2741)`. **Fix:** Use JSX file execution (Unicode works fine in .jsx files) or use ASCII alternatives (`--` instead of em dash).

### Stray Elements from Failed Scripts

When a script partially executes before failing, leftover elements can corrupt the auto-size calculation (artboard becomes much larger than intended). **Fix:** Close all documents using the inline JS close (see Section 1: "Before Execution"), wait 2-3 seconds, then create a fresh document. If MRAP errors persist after closing, use the force-kill recovery (see "MRAP Error" above).