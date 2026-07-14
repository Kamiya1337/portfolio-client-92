# Graph Report - portfolio-client-92  (2026-07-14)

## Corpus Check
- 17 files · ~83,080 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 82 nodes · 80 edges · 20 communities (9 shown, 11 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 6 edges (avg confidence: 0.88)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 9|Community 9]]
- [[_COMMUNITY_Community 11|Community 11]]
- [[_COMMUNITY_Community 12|Community 12]]
- [[_COMMUNITY_Community 13|Community 13]]
- [[_COMMUNITY_Community 14|Community 14]]
- [[_COMMUNITY_Community 15|Community 15]]
- [[_COMMUNITY_Community 16|Community 16]]
- [[_COMMUNITY_Community 19|Community 19]]

## God Nodes (most connected - your core abstractions)
1. `Google Drive Screenshot - Bài 3` - 8 edges
2. `scripts` - 5 edges
3. `portfolioData` - 5 edges
4. `React + Vite` - 5 edges
5. `Index HTML` - 3 edges
6. `App()` - 2 edges
7. `EvidenceTable()` - 2 edges
8. `HomeTab()` - 2 edges
9. `ProjectsTab()` - 2 edges
10. `RubricTable()` - 2 edges

## Surprising Connections (you probably didn't know these)
- `graphify` --conceptually_related_to--> `React + Vite`  [INFERRED]
  AGENTS.md → README.md
- `Index HTML` --references--> `Đại học Công nghệ Logo`  [EXTRACTED]
  index.html → public/logo.png
- `Index HTML` --calls--> `Main Entry Point`  [EXTRACTED]
  index.html → src/main.jsx
- `React + Vite` --conceptually_related_to--> `Index HTML`  [INFERRED]
  README.md → index.html

## Import Cycles
- None detected.

## Communities (20 total, 11 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.22
Nodes (8): EvidenceTable(), HomeTab(), ProjectsTab(), RubricTable(), Sidebar(), Summary(), portfolioData, App()

### Community 1 - "Community 1"
Cohesion: 0.15
Nodes (13): devDependencies, autoprefixer, eslint, @eslint/js, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, postcss (+5 more)

### Community 3 - "Community 3"
Cohesion: 0.22
Nodes (8): dependencies, lucide-react, react, react-dom, name, private, type, version

### Community 4 - "Community 4"
Cohesion: 0.22
Nodes (7): graphify, Index HTML, Đại học Công nghệ Logo, Expanding the ESLint configuration, React Compiler, React + Vite, Main Entry Point

### Community 5 - "Community 5"
Cohesion: 0.40
Nodes (5): scripts, build, dev, lint, preview

## Knowledge Gaps
- **35 isolated node(s):** `name`, `private`, `version`, `type`, `dev` (+30 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **11 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `devDependencies` connect `Community 1` to `Community 3`?**
  _High betweenness centrality (0.072) - this node is a cross-community bridge._
- **Why does `scripts` connect `Community 5` to `Community 3`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `React + Vite` (e.g. with `graphify` and `Index HTML`) actually correct?**
  _`React + Vite` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `name`, `private`, `version` to the rest of the system?**
  _35 weakly-connected nodes found - possible documentation gaps or missing edges._