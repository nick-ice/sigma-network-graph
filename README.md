# Sigma Hierarchy Bubbles plugin

Single file: `index.html` (no build step). An expandable bubble view of a **ragged hierarchy**: starts with the root
nodes, click a bubble to expand its children, keep going until there are no more levels. Clicking also writes the
selected node to a workbook control, so other elements can filter on it.

## Data shape
One row per node (parent/child table):

| node_id | parent_id | label | value | group |
|---|---|---|---|---|
| Sales | *(blank)* | Sales | 120 | |
| NA | Sales | North America | 70 | |

Blank parent = root. A parent that isn't in the data is treated as a root; cycles are broken automatically.
Depth can vary per branch.

## Editor-panel fields
| Field | Type | Purpose |
|---|---|---|
| Source | element | the hierarchy table |
| Node ID / Parent ID | columns | required |
| Label, Bubble size, Color by group | columns, optional | size by a number; color defaults to the root branch |
| Detail columns | columns (multi), optional | extra fields shown in the ⓘ detail card |
| Levels shown at start | text (default 1) | 1 = roots only, 2 = roots expanded, ... |
| Collapse siblings when expanding | toggle | accordion mode |
| Show labels | toggle | |
| Selected node ID | **variable (text)** | written on click (`''` = cleared) |
| Selected path | variable (text), optional | `Root > Child > Node` labels |
| On node select | **action-trigger** | fired after the variable(s) are written |
| Collapse all + clear | **action-effect** | workbook -> plugin reset |

## Interactions
Click bubble = select + expand/collapse (leaf = select only) · click background = clear selection ·
hover = highlight the path and children · drag nodes/background · wheel zoom · double-click background or **Fit** = refit ·
**ⓘ icon** on the hovered/selected bubble opens a detail card (level, children, total below, value + your detail columns; Esc or ✕ closes) · **Collapse all** · search any node (any depth): opens its path and selects it · breadcrumb at bottom-left (click an ancestor to select it).

## Wiring the filter in the workbook
1. Add a **text control**, bind the plugin's *Selected node ID* to it.
2. Filter other elements with it (`[Node ID] = [Selected]`, or include descendants via a path column / the *Selected path* variable).
3. Do **not** filter the plugin's own source with that control, or the hierarchy collapses on each click.

## Host / register
Hosted on GitHub Pages (repo `nick-ice/sigma-network-graph`). Pushing to `main` redeploys. Registered in csm-staging
via `POST /v2/plugins`; the plugin `url` is set-once, the file content can change freely.

## Large hierarchies

- **Paged data:** Sigma sends element data in chunks (~25k data points). The plugin loads every chunk (`subscribeToIncrementalElementData` + `fetchMoreElementData`) and shows "Loading hierarchy… N of M rows" until complete. Bind only the columns you need (extra *Detail columns* multiply the data points and the number of pages).
- **Max children per node** (editor field, default 30): a node with more children shows its largest by value plus a dashed "+N more" bubble; click it to reveal the next batch.
