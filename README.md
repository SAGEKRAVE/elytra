<div align="center">

# Elytra

**A fast, local-first, encrypted desktop notebook and knowledge studio.**

Your notes stay on your own disk. No cloud lock-in, no subscriptions, zero telemetry.

![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

## Overview

Elytra is a desktop application for writing, organizing, and connecting your knowledge. It is designed around a simple principle: your data belongs to you. Everything is stored locally and encrypted, with no account required and no information ever leaving your machine.

## Features

| | |
| --- | --- |
| **Local-first** | All data lives on your own disk. Elytra works fully offline. |
| **Encrypted** | Your notebook is stored encrypted at rest. |
| **Private** | No accounts, no subscriptions, and no telemetry of any kind. |
| **Fast and native** | A lightweight Tauri shell with a Rust backend and SQLite storage. |
| **Rich editing** | A TipTap-based editor with Markdown, code blocks, highlights, and images. |
| **Math and diagrams** | Typeset equations with KaTeX and draw diagrams with Mermaid. |
| **Visual thinking** | Interactive node-and-edge views powered by React Flow. |

## Getting Started

### Download

A prebuilt Windows executable, [`Elytra.exe`](./Elytra.exe), is available in the root of this repository. Download it and run it directly. No installer or sign-up is needed.

### Run from source

Requires [Node.js](https://nodejs.org/), [Rust](https://www.rust-lang.org/tools/install), and the [Tauri prerequisites](https://tauri.app/start/prerequisites/) for your platform.

```bash
npm install
npm run tauri dev
```

To produce a production build:

```bash
npm run tauri build
```

## Built With

- [Tauri 2](https://tauri.app/) and Rust for the desktop runtime
- [React](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), and [Vite](https://vite.dev/) for the interface
- [Tailwind CSS](https://tailwindcss.com/) for styling
- [Zustand](https://zustand.docs.pmnd.rs/) for state management
- [TipTap](https://tiptap.dev/), [KaTeX](https://katex.org/), [Mermaid](https://mermaid.js.org/), and [React Flow](https://reactflow.dev/) for editing and visualization
- [SQLite](https://www.sqlite.org/) for local storage

## License

No license has been specified yet. Add a `LICENSE` file to define the terms of use.
