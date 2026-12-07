# Graph Report - copilot-hack  (2026-12-07)

## Corpus Check
- Corpus is ~6,876 words - fits in a single context window. You may not need a graph.

## Summary
- 143 nodes · 159 edges · 18 communities (9 shown, 9 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 16 edges (avg confidence: 0.82)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 9 edges
2. `Challenge 1: Create model and data` - 8 edges
3. `Challenge 2: Expose data through an API` - 8 edges
4. `Exploring GitHub Copilot (hackathon)` - 7 edges
5. `app` - 6 edges
6. `scripts` - 6 edges
7. `Challenge 0: Getting started with GitHub Copilot` - 6 edges
8. `Challenge 3: Create a user experience (frontend)` - 6 edges
9. `db` - 5 edges
10. `updates` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Copilot not Autopilot (developer needed)` --semantically_similar_to--> `Challenge 3: Create a user experience (frontend)`  [INFERRED] [semantically similar]
  copilot-tips.md → content/3-create-frontend.md
- `Green path (model, API, frontend)` --semantically_similar_to--> `Flight delay prediction scenario`  [INFERRED] [semantically similar]
  admin/README.md → hackathon.md
- `Challenge 1: Create model and data` --references--> `FAA 2013 US flights dataset (flights.csv)`  [EXTRACTED]
  content/1-create-model-data.md → hackathon.md
- `Mentor preparation and common questions` --references--> `Challenge 0: Getting started with GitHub Copilot`  [EXTRACTED]
  admin/workshop-flow.md → content/0-get-started.md
- `Header comment as context for Copilot` --rationale_for--> `Challenge 2: Expose data through an API`  [INFERRED]
  copilot-tips.md → content/2-create-api.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Workshop challenges 0 to 3** — content_0_get_started, content_1_create_model_data, content_2_create_api, content_3_create_frontend [EXTRACTED 1.00]
- **Community and governance docs** — contributing, code_of_conduct, security_policy, support, license_mit [INFERRED 0.75]
- **Possible solution stack (model, Flask API, Svelte frontend)** — content_1_create_model_data_delay_model, content_2_create_api_flask_fastapi, possible_solution_client_readme_sveltekit [INFERRED 0.85]

## Communities (18 total, 9 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.12
Nodes (21): Suggested one-day schedule, Challenge 0: Getting started with GitHub Copilot, GitHub Copilot IDE extension, Challenge 1: Create model and data, Airports list CSV (names and ids), Flight delay (>15 min) prediction model, pandas, scikit-learn and Jupyter notebooks, Challenge 2: Expose data through an API (+13 more)

### Community 1 - "Community 1"
Cohesion: 0.13
Nodes (19): devDependencies, svelte@^5.19.10, svelte-check@^4.1.4, @sveltejs/adapter-auto@^4.0.0, @sveltejs/kit@^2.17.1, tslib@^2.8.1, typescript@^5.7.3, vite@^6.1.0 (+11 more)

### Community 2 - "Community 2"
Cohesion: 0.11
Nodes (17): build, command, env_file, network_mode, volumes, context, dockerfile, env_file (+9 more)

### Community 3 - "Community 3"
Cohesion: 0.14
Nodes (15): Administering the Copilot hack workshop, Green path (model, API, frontend), Workshop requirements (Copilot access, dev environment), Repository structure and preparation, Codespace prebuild, Create customer repository from template (private/internal), Workshop flow, Mentor preparation and common questions (+7 more)

### Community 4 - "Community 4"
Cohesion: 0.14
Nodes (13): npm-development, npm-production, dependency-type, update-types, dependency-type, update-types, interval, updates (+5 more)

### Community 5 - "Community 5"
Cohesion: 0.17
Nodes (11): compilerOptions, allowJs, checkJs, esModuleInterop, forceConsistentCasingInFileNames, resolveJsonModule, skipLibCheck, sourceMap (+3 more)

### Community 6 - "Community 6"
Cohesion: 0.29
Nodes (3): after_request(), airports(), predict()

### Community 7 - "Community 7"
Cohesion: 0.33
Nodes (6): scripts, build, check, check:watch, dev, preview

### Community 10 - "Community 10"
Cohesion: 0.67
Nodes (3): Contributor Covenant Code of Conduct, Contributing guide, MIT License

## Knowledge Gaps
- **10 isolated node(s):** `./.svelte-kit/tsconfig.json`, `data`, `form`, `GitHub Copilot IDE extension`, `CORS issues when calling API` (+5 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 67 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **9 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Exploring GitHub Copilot (hackathon)` connect `Community 0` to `Community 3`?**
  _High betweenness centrality (0.029) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `Challenge 2: Expose data through an API` (e.g. with `Suggested one-day schedule` and `Header comment as context for Copilot`) actually correct?**
  _`Challenge 2: Expose data through an API` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `./.svelte-kit/tsconfig.json`, `data`, `form` to the rest of the system?**
  _10 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.12333333333333334 - nodes in this community are weakly interconnected._
- **Why does `Coding with an AI pair programmer (README)` connect `Community 0` to `Community 10`, `Community 3`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.13333333333333333 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._