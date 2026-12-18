<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/workbench-dark.svg">
  <img src="./assets/workbench-light.svg" width="960" alt="An engineering workbench connecting a browser engine, a terminal renderer, a compiler pipeline, and native OS boundaries.">
</picture>

### Hey, I'm Raj <img src="./assets/wave.gif" alt="Waving hand" width="34" align="middle">

Mostly TypeScript and Rust. I work on web frameworks and build tooling, browsers and desktop apps, runtimes and compilers, and agent harnesses with the evals around them. This page is the code; the longer stories are on [rajaniraiyn.dev](https://rajaniraiyn.dev).

**Now:** Software Engineer at [Abacus.AI](https://abacus.ai) · **Before:** Founding Engineer at Portal, Chromium engineer at Santa Browser

### Work

**Abacus.AI** · Software Engineer · Mar 2026 to now

- Shared Rust + TypeScript coding-agent runtime behind the CLI, VS Code fork (CodeLLM), VS Code extension, and desktop app
- **~50%** lower cost per task on CodeLLM, **#1** on Terminal-Bench 2, internal evals grown from 11 to 27 tasks
- Split-buffer terminal renderer: **8.1x** faster first paint (`2,013 → 247 ms`), p95 keystroke-to-frame `4.76 → 1.10 ms`
- Desktop releases: **5.6x** smaller `app.asar` (`397 → 71 MB`), **88%** smaller macOS ARM64 update (`726 → 84 MB` on the tested pair), and an AG-UI renderer rewrite of the open-source [abacusai-bot](https://github.com/abacusai/abacusai-bot/pulls?q=is%3Apr+author%3ARajaniraiyn+is%3Amerged) (167 merged PRs)

**Portal** · Founding Engineer · Dec 2023 to Mar 2026

- **5,492+** commits, over 60% of core repo history, across the browser, SDK, agent backend, and search
- Chromium/Electron AI browser: Objective-C++ trackpad gestures, Chrome extensions, CDP browser agent with cross-iframe accessibility trees
- 5-package multi-provider inference SDK, and a zero-downtime move of **15,150** active accounts to Postgres + `pgvector`

**Santa Browser** · Project Intern, then Software Developer · Jan 2022 to Dec 2023

- Chromium C++ on Windows and Android: custom Mojo IPC for a **13%** faster New Tab Page, filter-list ad blocking
- Windows mini-installer WebUI and Playwright end-to-end suites

### Shipped open source

| Project | What it is | Proof |
| :-- | :-- | :-- |
| [**CefSwift**](https://github.com/Rajaniraiyn/CefSwift) | Chromium browsers in Swift 6 and SwiftUI on prebuilt CEF | 16 tabs on M2: 842 MiB vs Chrome's 1,096 MiB |
| [**jzon-rs**](https://github.com/Rajaniraiyn/jzon-rs) | Zero-copy Rust JSON with hand-written NEON and AVX2 kernels | 57.7 GiB/s serialize, up to 3.9x `serde_json`, 122★ |
| [**unffi**](https://github.com/Rajaniraiyn/unffi) | One FFI schema for Bun, Deno, and Node | C-header codegen via `unplugin` |
| [**react-alien-signals**](https://github.com/Rajaniraiyn/react-alien-signals) | Tear-free React 19 hooks for Alien Signals | Checked against React Compiler in CI, 71★ |
| [**caffeinate**](https://github.com/Rajaniraiyn/caffeinate) | Keep-awake CLI for Windows, Linux, and macOS in Rust | 14 release artifacts per tag (MSI, DEB, RPM, musl) |
| [**svelte-sound**](https://github.com/Rajaniraiyn/svelte-sound) | Sound effects for Svelte 5 UI | 20K+ npm downloads |
| [**ai-sdk-solid**](https://github.com/Rajaniraiyn/ai-sdk-solid) | SolidJS bindings for the Vercel AI SDK | Streams straight into signals |

Older: [windows11](https://github.com/Rajaniraiyn/windows11) (109★) · [awesome-electron-browsers](https://github.com/Rajaniraiyn/awesome-electron-browsers) (98★) · [Continuum Design System](https://cds-design.github.io)

### Systems lab

Experiments kept for their design notes and measurements, not maintained as packages.

| Project | Idea |
| :-- | :-- |
| [**tsllvm**](https://github.com/Rajaniraiyn/tsllvm) | JS/TS to native AOT on OXC, MLIR, and LLVM. No interpreter fallback, 750+ commits |
| [**koi**](https://github.com/Rajaniraiyn/koi) | Agent client on `nsh` for six OSes, speaking ACP, Claude, and Codex protocols |
| [**arut-land/a**](https://github.com/arut-land/a) · [**one**](https://github.com/arut-land/one) | Per-user Rust agent daemon without `tokio`: 33 crates, under 10 MiB idle RSS |
| [**actuate**](https://github.com/Rajaniraiyn/actuate) · [**gdp-rs**](https://github.com/Rajaniraiyn/gdp-rs) | Native UI automation for agents, and `no_std` compile-time proofs |

### Upstream

79 merged PRs in other people's repos. The ones that matter:

| Repo | Merged | Highlights |
| :-- | :-: | :-- |
| [**longbridge/nsh**](https://github.com/longbridge/nsh/commits/main/?author=Rajaniraiyn) | 46 | macOS haptics and SF Symbols, Windows HWND focus and PerMonitorV2, Linux GTK, Android audio. 100+ issues filed |
| [**assistant-ui**](https://github.com/assistant-ui/assistant-ui/pulls?q=is%3Apr+author%3ARajaniraiyn+is%3Amerged) | 5 | Local runtime streaming, thread import/export, reset |
| [**Agent Squad**](https://github.com/2FastLabs/agent-squad/pulls?q=is%3Apr+author%3ARajaniraiyn+is%3Amerged) | 5 | SQLite/libsql conversation storage, OpenAI classifier |
| [**Tauri**](https://github.com/tauri-apps/tauri/pull/9890) · [**Zutron**](https://github.com/goosewobbler/zutron/pull/67) · [**BoltFFI**](https://github.com/boltffi/boltffi/pull/249) | 3 | `const fn` dev API, Electron `WebContentsView` sync, Android JNI crash fix |

Still open: a Windows IOCP wakeup race fix in [smol-rs/polling#272](https://github.com/smol-rs/polling/pull/272), and a `ViewTransition` bug report in [TanStack/router#7906](https://github.com/TanStack/router/issues/7906).

### Stack

**Daily:** Rust · TypeScript · React · Bun · Vite · Electron · Chromium/CEF<br>
**Often:** C++ / Objective-C++ · Swift · SolidJS · Svelte · Tauri · `nsh` · LLVM/MLIR · OXC · Postgres · SQLite · Cloudflare Workers

[![Portfolio](https://img.shields.io/badge/Portfolio-272b30?style=flat-square)](https://rajaniraiyn.dev) [![LinkedIn](https://img.shields.io/badge/LinkedIn-272b30?style=flat-square)](https://www.linkedin.com/in/rajaniraiyn/) [![X](https://img.shields.io/badge/X-272b30?style=flat-square)](https://x.com/rajaniraiyn) [![DEV](https://img.shields.io/badge/DEV-272b30?style=flat-square)](https://dev.to/rajaniraiyn) [![Say hello](https://img.shields.io/badge/Say_hello-b9472c?style=flat-square)](mailto:rajaniraiyn@gmail.com)
