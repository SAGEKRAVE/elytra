# ELYTRA

**A fast, 100% local-first, encrypted desktop notebook & knowledge studio.**

Built with **Tauri 2, Rust, React, TypeScript, and SQLite**, Elytra keeps everything on your own disk—no cloud lock-in, no subscriptions, and zero telemetry.

## Why Elytra?
- **True Local-First & Private:** Plain `.md` notes and assets live cleanly on your filesystem, indexed locally with SQLite FTS5.
- **Zero-Knowledge Note Encryption:** Lock sensitive notes as `.elytra` files using **Argon2id + XChaCha20-Poly1305**—encrypted notes are never indexed in plaintext.
- **Instant & Lightweight:** Native desktop binary (~8.5 MB) with sub-second startup and low memory usage.

## Key Features
- **Hybrid Rich-Text & Markdown Editor:** Tiptap-powered editor with `/` slash commands, floating toolbar, custom text presets, drag-and-drop/paste images, **KaTeX LaTeX math** (`$...$`, `$$...$$`), and live **Mermaid** diagrams.
- **Networked Knowledge:** `[[Wikilink]]` autocomplete, section/line references (`[[Note#Heading]]`, `[[Note#L12]]`), live section embeds (`![[Note#Heading]]`), and an automatic **Backlinks** panel.
- **Daily Notes & Mini Calendar:** One-click *Today's Note* and a collapsible calendar highlighting days with notes.
- **Local Databases:** Notion-style **Table & Kanban** views backed by SQLite.
- **Spatial Canvas & Knowledge Graph:** Brainstorm on an infinite node canvas (with one-click Canvas-to-Markdown conversion) and explore note connections in an interactive **Graph View**.
- **Tabbed & Split-Pane Editing:** Open multiple notes in tabs or side-by-side with a draggable divider, plus **Export to PDF** and self-contained **Markdown + Assets** bundles.
- **Aesthetic Studio & Mechanical Sound Packs:** 12 curated dark & light themes, custom Google Fonts, motion controls, and 11 built-in mechanical keyboard sound packs (plus custom `.zip` pack import).
