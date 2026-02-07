# Decision Framework: Data → Visual Encoding → Composition

How to choose what kind of diagram to make. Work through these steps IN ORDER before writing any code.

## Step 1: Identify Data Dimensions

List every dimension in the information you need to convey. Classify each:

**Quantitative** — has magnitude, can be compared numerically
- Volume, count, rate (e.g., 2M events/day)
- Cost, price, budget (e.g., $1,500/mo)
- Duration, latency (e.g., p99 < 2s)
- Size, capacity (e.g., 14 TB)
- Ratio, percentage (e.g., 70/30 split)

**Categorical** — distinct groups, no inherent order
- Type or role (e.g., batch vs. real-time)
- Component category (e.g., ingestion, processing, storage)
- Owner, team, department

**Relational** — connections between things
- Flow / sequence (A feeds into B)
- Hierarchy / containment (A contains B)
- Dependency (A requires B)
- Association (A relates to B)

**Ordinal** — categories with meaningful order
- Pipeline stages (ingest → process → store → serve)
- Priority levels (P0, P1, P2)
- Maturity phases (raw → cleaned → enriched → served)

## Step 2: Rank by Communication Priority

A diagram can effectively encode 2–3 dimensions. Trying to encode 5+ creates noise. Ask:

1. What is the ONE thing a viewer should understand in the first 3 seconds?
2. What is the second thing they should notice?
3. What details reward closer inspection?

Map these to primary, secondary, and tertiary encodings. Everything else is annotation text — important but not visually encoded.

**Example — data pipeline architecture:**
- Primary: the flow of data through stages (relational + ordinal)
- Secondary: volume at each stage (quantitative)
- Tertiary: cost per stage (quantitative)
- Annotation only: technology names, latency numbers

## Step 3: Map Dimensions to Visual Channels

### Channel Effectiveness Hierarchy (Cleveland & McGill)

For **quantitative** data, ranked most to least perceptually accurate:

| Rank | Channel | Example | Dynamic range needed |
|------|---------|---------|---------------------|
| 1 | Position on common scale | Bar chart heights | Low — even small differences visible |
| 2 | Length / width | Sankey band width | Medium — needs ~2:1 min ratio |
| 3 | Angle / slope | Slope chart lines | Medium |
| 4 | Area | Circle/bubble size | High — needs ~4:1 min ratio |
| 5 | Color luminance | Light-to-dark shading | Low precision, ~5 distinguishable levels |
| 6 | Color saturation | Pale-to-vivid | Very low precision, ~3-4 levels |

For **categorical** data:

| Rank | Channel | Max categories |
|------|---------|---------------|
| 1 | Spatial grouping | Unlimited (groups by proximity) |
| 2 | Color hue | 5-7 distinguishable |
| 3 | Shape | 4-5 distinguishable |
| 4 | Line style (solid/dash/dot) | 3 distinguishable |

For **relational** data:

| Rank | Channel | Use for |
|------|---------|---------|
| 1 | Connection (line/edge) | Flow, dependency |
| 2 | Containment (nesting) | Hierarchy, grouping |
| 3 | Proximity (spatial closeness) | Association, similarity |

For **ordinal** data:

| Rank | Channel | Use for |
|------|---------|---------|
| 1 | Spatial position (left→right or top→bottom) | Stages, sequences |
| 2 | Color luminance gradient | Levels, phases |

### Assignment Rules

- **Primary dimension** gets the most effective available channel
- **Secondary dimension** gets the next most effective channel that doesn't conflict
- Two dimensions CANNOT share a channel (e.g., can't use color hue for both category AND importance)
- Channels must be visually independent — the viewer must be able to read each encoding separately

## Step 4: Check Dynamic Range

**Critical.** The visual channel must have enough dynamic range AT THE DIAGRAM'S ACTUAL SCALE to show the differences that matter.

**Test:** At the pixel dimensions you'll render, can a viewer distinguish the smallest value from the largest?

Failure examples from real iterations:
- **Area encoding at small scale:** Circles representing $200/mo vs $2,000/mo need a 10:1 area ratio. At diagram scale, the $200 circle was 2.2px radius and the $2,000 circle was 7px radius. The difference was barely visible. **Fix:** Use length encoding instead, or increase the diagram scale.
- **Line width encoding:** 1.4M events/day (2pt line) vs 0.6M events/day (0.9pt line). At render scale, both looked like thin lines. **Fix:** Either increase the width range (e.g., 1pt to 8pt) or switch to band/area encoding.
- **Color luminance with few values:** Encoding 3 levels of priority as 3 shades of blue. Works fine — luminance handles 3-5 levels well.

**Rules of thumb:**
- Length/width encoding: minimum ratio 2:1 between smallest and largest
- Area encoding: minimum ratio 4:1 (because we perceive area poorly)
- Color luminance: maximum 5 distinct levels
- At any given pixel scale, test: "Can I see the difference without the labels?"

## Step 5: Select or Compose a Diagram Structure

With your dimension→channel mapping decided, find a composition in `references/compositions.md` that uses those channels. If no single composition fits, compose elements from multiple patterns.

The composition is a CONTAINER for your visual encodings — not a template to fill in. Choose based on which visual channels you need, not based on "what type of diagram this is."

**Selection logic:**

If primary encoding is... → Consider:
- Flow + volume → Sankey / band diagram
- Hierarchy + grouping → Layered architecture, treemap
- Sequence + decisions → Flowchart
- Comparison across categories → Small multiples, grouped bars
- Two continuous variables → Scatter plot
- Part-of-whole proportions → Stacked bar, waffle chart
- Change between states → Slope chart
- Network + node sizing → Bubble network (but verify area dynamic range!)
- Categorical × categorical → Matrix / heatmap
- Transformation over stages → Shape progression

See `references/compositions.md` for implementation details, success criteria, and failure modes for each.