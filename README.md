# obsy

Local-first Markdown vault note-taking app written in Rust.
Wikilinks, graph view, backlinks, search, and themes in **22 MB of RAM**.

![demo](site/img/obsy-demo.gif)

Built from scratch with no embedded browser or third-party runtime: a single Rust process from the indexing engine to the UI. Your vault remains a plain folder of Markdown files readable by any editor.

## Measured Memory

| Context | obsy | Obsidian (Electron) |
|---|---|---|
| Native UI, idle | **22 MB** | 180 to 250 MB (reported) |
| Native UI, 5,000-note vault | **71 MB**, no spikes | N/A |
| Web UI (embedded HTML engine) | **127 MB** | N/A |

Full-process RSS measurements with software rendering and reproducible protocol: [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md).

## Features

- **Vault**: recursive scan, YAML frontmatter, tags, aliases, backlinks and outgoing links, vault-confined atomic file operations, trash, `.zip` import/export, snapshots.
- **Editor**: source syntax highlighting (18 fragment types), live preview (headings, nested lists, tasks, tables, callouts, tags), editable properties, atomic saves, multi-tab with unsaved buffer preservation.
- **Navigation**: quick switcher (`Ctrl+K`, fuzzy search, recent notes), command palette (`Ctrl+P`), global search with operators (`path:`, `tag:`, `line:`, negation) and replace, in-note search (`Ctrl+F`).
- **Graph**: interactive force-directed graph, pan/zoom, folder-colored nodes, drag-and-drop, global and local views.
- **Organization**: monthly calendar with daily notes, templates (`{{title}}`, `{{date}}`), bookmarks, recent notes.
- **Export**: PDF export, static site publishing with internal links and per-page backlinks, vault export.
- **Appearance**: light and dark themes, bundled fonts and icons (Inter, Lucide), persistent resizable panes.
- **Engine**: local HTTP service (`/files`, `/search`, `/graph`, `/backlinks`, `/metadata`, `/sync`, 23 operations) with path confinement; the same engine powers both UIs.

Keybindings follow Obsidian conventions and can be remapped via `hotkeys.json`.

## Install

Prebuilt binaries for Linux (x64), macOS (x64, arm64), and Windows (x64) are on the [Releases](https://github.com/j0ltdevv/obsy/releases) page.

Build from source (Rust 1.75+):

```sh
cargo build --release --bin obsy
./target/release/obsy
```

Launches on a demo vault; point it to your existing Markdown folder.

## Architecture

```
src/vault/    vault: scan, index, links, themes, export (testable without UI)
src/engine/   HTTP engine: REST API + confined /sync bridge
src/ui/       native iced UI (22 MB)
src/app/      state and I/O for the native UI
web/          web UI (127 MB with embedded HTML engine)
```

Docs: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/MANUEL.md`](docs/MANUEL.md), [`docs/ROADMAP-PARITE.md`](docs/ROADMAP-PARITE.md).
Landing page: [`site/index.html`](site/index.html).

## Scope

Covers the local core. Not included: multi-device sync, third-party Obsidian JS/CSS plugins, and mobile apps (each requires dedicated architecture choices).

## License

MIT. Bundled fonts and icons keep their respective licenses (Inter OFL, Lucide ISC); see [`THIRD-PARTY.md`](THIRD-PARTY.md).
