# Sigma Network Graph plugin

Single file: `index.html` (no build step). Force-directed network graph with click-to-filter writeback.

## Editor-panel fields (what you bind in the workbook)

| Field | Type | Purpose |
|---|---|---|
| Source (`source`) | element | Edge-list table/element |
| Source Node (`sourceCol`) | column | "from" node |
| Target Node (`targetCol`) | column | "to" node |
| Edge Weight (`weightCol`) | column, optional | thickness + min-weight slider |
| Group / Color (`groupCol`) | column, optional | colors the "from" node |
| Max nodes | text, default 500 | keeps heaviest nodes if exceeded |
| Show labels / direction arrows | toggles | |
| Selected node (`selected`) | **variable (text)** | written when a node is clicked (`''` = cleared) |
| On node select (`onSelect`) | **action-trigger** | fired after the variable is written |
| Clear selection (`onReset`) | **action-effect** | workbook -> plugin: clears selection |

## Interactions
Hover = focus neighbors · click node = select (writes variable, fires action) · click background = clear ·
drag node/background · wheel zoom · double-click background = fit · search box (Enter selects first match) ·
min-weight slider.

## Wiring the filter in the workbook
1. Add a **text control** (e.g. `Selected Node`) and bind the plugin's *Selected node* field to it.
2. Use that control as a filter on the *other* elements (tables/charts): `[Node] = [Selected Node]` (or "is null/empty" = no filter).
3. Optional: add an action on the plugin's *On node select* trigger.
4. **Do not filter the plugin's own source element by that control** — the graph would collapse to the selected node
   on every click. Point the plugin at an unfiltered copy (put it on a hidden page).

## Host on GitHub Pages
```bash
cd "/Users/nickice/Claude Code/sigma-network-graph"
gh auth login                       # one-time
gh repo create sigma-network-graph --public --source=. --push
gh api -X POST repos/:owner/sigma-network-graph/pages -f "source[branch]=main" -f "source[path]=/"
```
URL will be `https://<your-user>.github.io/sigma-network-graph/` (takes ~1 min to go live).
(`git init` + first commit are needed before `--push` if this folder isn't a repo yet.)

## Register in Sigma (may need org-admin)
```bash
curl -X POST "$SIGMA_BASE_URL/v2/plugins" \
  -H "Authorization: Bearer $SIGMA_API_TOKEN" -H "Content-Type: application/json" \
  -d '{"name":"Network Graph","description":"Force-directed network graph with click-to-filter","url":"https://<your-user>.github.io/sigma-network-graph/","type":"element"}'
```
A 404 on POST can still mean success — confirm with `GET /v2/plugins`. `url` is set-once: if it moves, register again.
Then add it in a workbook: **+ Element -> Plugins -> Network Graph**.
