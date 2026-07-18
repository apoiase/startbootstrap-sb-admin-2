# Graph Report - .  (2026-07-18)

## Corpus Check
- 21 files · ~348,208 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 74 nodes · 62 edges · 17 communities (7 shown, 10 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 5 edges (avg confidence: 0.78)
- Token cost: 4,500 input · 0 output

## Community Hubs (Navigation)
- Manifest npm (package.json)
- Manifest Bower (bower.json)
- Dependencias vendoradas
- DevDependencies do Gulp
- Demo Flot
- Nucleo custom (JS + paginas principais)
- Scripts npm
- Demo Morris.js
- Pagina blank
- Pagina buttons
- Pagina forms
- Pagina grid
- Pagina icons Font Awesome
- Pagina notifications
- Pagina panels-wells
- Pagina tables (DataTables)
- Pagina typography

## God Nodes (most connected - your core abstractions)
1. `scripts` - 5 edges
2. `doPlot()` - 3 edges
3. `license` - 3 edges
4. `repository` - 3 edges
5. `Dashboard home page` - 3 edges
6. `resolutions` - 2 edges
7. `plot()` - 2 edges
8. `euroFormatter()` - 2 edges
9. `homepage` - 1 edges
10. `authors` - 1 edges

## Surprising Connections (you probably didn't know these)
- `SB Admin 2 (Start Bootstrap template)` --conceptually_related_to--> `Dashboard home page`  [EXTRACTED]
  README.md → pages/index.html
- `Root redirect page` --references--> `Dashboard home page`  [EXTRACTED]
  index.html → pages/index.html

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Bootstrap component showcase pages** — pages_tables_datatables_page, pages_icons_fontawesome_page, pages_forms_forms_page, pages_buttons_buttons_page, pages_grid_grid_page, pages_notifications_notifications_page, pages_panels_wells_panels_page, pages_typography_typography_page, pages_blank_blank_page [INFERRED 0.85]

## Communities (17 total, 10 thin omitted)

### Community 0 - "Manifest npm (package.json)"
Cohesion: 0.14
Nodes (12): author, homepage, license, type, url, main, name, repository (+4 more)

### Community 1 - "Manifest Bower (bower.json)"
Cohesion: 0.17
Nodes (11): authors, description, homepage, ignore, keywords, license, main, name (+3 more)

### Community 2 - "Dependencias vendoradas"
Cohesion: 0.17
Nodes (12): dependencies, bootstrap, bootstrap-social, datatables, datatables-plugins, datatables-responsive, flot, flot.tooltip (+4 more)

### Community 3 - "DevDependencies do Gulp"
Cohesion: 0.22
Nodes (9): devDependencies, browser-sync, gulp, gulp-clean-css, gulp-header, gulp-less, gulp-rename, gulp-uglify (+1 more)

### Community 4 - "Demo Flot"
Cohesion: 0.47
Nodes (4): doPlot(), euroFormatter(), plot(), Flot charts showcase page

### Community 5 - "Nucleo custom (JS + paginas principais)"
Cohesion: 0.40
Nodes (4): Root redirect page, Dashboard home page, Login / forgot-password page, SB Admin 2 (Start Bootstrap template)

### Community 6 - "Scripts npm"
Cohesion: 0.40
Nodes (5): scripts, build, gulp, http-server, start

## Knowledge Gaps
- **57 isolated node(s):** `name`, `homepage`, `version`, `authors`, `description` (+52 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `dependencies` connect `Dependencias vendoradas` to `Manifest Bower (bower.json)`?**
  _High betweenness centrality (0.071) - this node is a cross-community bridge._
- **Why does `devDependencies` connect `DevDependencies do Gulp` to `Manifest npm (package.json)`?**
  _High betweenness centrality (0.068) - this node is a cross-community bridge._
- **Why does `scripts` connect `Scripts npm` to `Manifest npm (package.json)`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **What connects `name`, `homepage`, `version` to the rest of the system?**
  _57 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Manifest npm (package.json)` be split into smaller, more focused modules?**
  _Cohesion score 0.14285714285714285 - nodes in this community are weakly interconnected._