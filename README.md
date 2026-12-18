<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/workbench-dark.svg">
  <img src="./assets/workbench-light.svg" width="960" alt="An engineering workbench connecting a browser engine, a terminal renderer, a compiler pipeline, and native OS boundaries.">
</picture>

### Hey, I'm Raj <img src="./assets/wave.gif" alt="Waving hand" width="34" align="middle">

**Rajaniraiyn Rajagiri**. I build the systems and interaction layer underneath client software: **native Chromium & VS Code forks**, **cross-OS desktop & CLI toolchains**, **JS/TS compilers & native runtimes**, **reactive UI**, and **AI agent harnesses**.

- **Browsers, Editors & OS Integration** · Native Chromium C++ & Mojo IPC, VS Code editor forks, prebuilt CEF in SwiftUI, custom Electron/Tauri shells, and differential updaters across macOS, Windows, and Linux.
- **Runtimes, Compilers & Performance** · Rust zero-copy SIMD parsers, JS/TS-to-native AOT compilation (OXC + MLIR + LLVM), cross-runtime `dlopen` FFI across Bun, Deno, and Node.js.
- **Interaction & Agent Systems** · Flicker-free split-buffer terminal renderers, tear-free React/Solid signals, AST multi-shell sandboxing, and multi-surface coding-agent runtimes.

### Product engineering

- **Abacus.AI** *(Software Engineer, Mar 2026 to Present)* · Shared Rust + TypeScript coding-agent runtime across the CLI, VS Code fork (CodeLLM), VS Code extension, and desktop app. Cut cost per task by **~50%**, helped reach **#1 on Terminal-Bench 2**, built a split-buffer TUI (**8.1x** faster first paint, `2,013 → 247 ms`), shrank desktop `app.asar` **5.6x** (`397 → 71 MB`), cut macOS ARM64 differential updates **88%** (`726 → 84 MB`), and led the AG-UI renderer rewrite + web split in [`abacusai/abacusai-bot`](https://github.com/abacusai/abacusai-bot/pull/110).
- **Portal** *(Founding Engineer, Dec 2023 to Mar 2026)* · Authored >60% of commits (`5,492+`) across the custom Chromium/Electron AI browser, 5-package HTTP inference SDK, CDP cross-iframe accessibility engine, Objective-C++ macOS trackpad gestures, Chrome extensions, and zero-downtime migration of `15,150` active accounts to PostgreSQL + `pgvector`.
- **Santa Browser** *(Software Developer, Jan 2022 to Dec 2023)* · Worked directly in the native Chromium C++ tree across Windows and Android: custom Mojo IPC (**13%** faster New Tab Page), filter-list ad blocking, Windows mini-installer WebUI, and Playwright regression suites.

### Shipped open source

- **[CefSwift](https://github.com/Rajaniraiyn/CefSwift)** · Native macOS Chromium browsers in Swift 6 & SwiftUI on official prebuilt CEF: Chrome tabs, Web Store extensions, profiles, sandboxed VideoToolbox H.264/HEVC decoding, and lower 16-tab RSS/idle CPU than Chrome without building Chromium.
- **[jzon-rs](https://github.com/Rajaniraiyn/jzon-rs)** · Compile-time monomorphized zero-copy JSON for Rust with single-instruction `u64` field dispatch, hand-written `aarch64` NEON & `x86_64` AVX2 SIMD (**57.7 GiB/s** peak serialize, up to **3.9x** `serde_json`), and a one-line `[patch.crates-io]` drop-in.
- **[unffi](https://github.com/Rajaniraiyn/unffi)** · Zero-branch cross-runtime FFI over `bun:ffi`, `Deno.dlopen`, and `node:ffi` (`koffi` fallback) with `using` disposables and a Vite `unplugin` C-header binding generator.
- **[react-alien-signals](https://github.com/Rajaniraiyn/react-alien-signals)** · Concurrency-safe React 19 hooks over Alien Signals, verified against React Compiler in CI with commit-gated SSR effect scopes.
- **[caffeinate](https://github.com/Rajaniraiyn/caffeinate)** · Cross-OS power-inhibition CLI in Rust shipping 14 release artifacts per tag (Windows MSI/portable, Linux DEB/RPM/musl/glibc, macOS `objc2`).
- **[svelte-sound](https://github.com/Rajaniraiyn/svelte-sound)** & **[ai-sdk-solid](https://github.com/Rajaniraiyn/ai-sdk-solid)** · Declarative DOM audio interactions for Svelte 5 (`20K+` npm downloads) and fine-grained SolidJS streaming bindings for the AI SDK.
- **Earlier builds (2021 to 2023)** · **[windows11](https://github.com/Rajaniraiyn/windows11)** (`109★`, vanilla HTML/CSS/JS desktop recreation) · **[awesome-electron-browsers](https://github.com/Rajaniraiyn/awesome-electron-browsers)** (`98★`) · **[Continuum Design System](https://cds-design.github.io)**.

### Systems lab & architecture explorations

*Bounded research sprints and architecture prototypes, documented for their design trade-offs and measurements rather than maintained as general-purpose packages:*

- **[tsllvm](https://github.com/Rajaniraiyn/tsllvm)** · 750+-commit JS/TS-to-native AOT compiler on OXC, MLIR, and LLVM with zero interpreter fallback (continuing [`@rajlang`](https://github.com/rajlang) from 2021).
- **[koi](https://github.com/Rajaniraiyn/koi)** · Six-OS (`macOS`, `Windows`, `Linux`, `iOS`, `Android`, `Web`) agent client exploration on `nsh`, unifying ACP, Claude, and Codex protocols (`DESIGN.md`).
- **[arut-land/a](https://github.com/arut-land/a)** & **[one](https://github.com/arut-land/one)** · 33-crate, zero-`tokio` per-user Rust agent daemon (`<10 MiB` idle RSS target, 20 extension crates, 72 allocator/indexing perf notes) paired with native SwiftUI, Compose, and Linux surfaces.
- **[actuate](https://github.com/Rajaniraiyn/actuate)** & **[gdp-rs](https://github.com/Rajaniraiyn/gdp-rs)** · Cross-OS native UI automation for agents in Rust, and `no_std` *Ghosts of Departed Proofs* compile-time invariants.

### Upstream contributions

- **[longbridge/nsh](https://github.com/longbridge/nsh/commits/main/?author=Rajaniraiyn)** · **46 merged PRs & 100+ issues filed** (`v0.10.0` contributor) across macOS, Windows, Linux, Android, headless testing, keymaps, diff view, terminal, and core: macOS trackpad haptics (`NSHapticFeedbackManager`, `#5463`) & SF Symbols (`#5466`), Windows hosted-HWND focus/clipping/drag capture (`#6604` to `#6606`) & PerMonitorV2 manifests (`#5449`), Linux GTK overlay framing & keypad navigation (`#6711`, `#6697`), Android pointer click audio (`#5450`), `moveToTrash` (`#5442`), `DiffView` stats (`#5441`, `#5443`), and `element::to_json` (`#5418`).
- **Desktop, Web & Routing** · **[tauri-apps/tauri](https://github.com/tauri-apps/tauri/pull/9890)** (`const fn` dev-mode API) · **[TanStack/router](https://github.com/tanstack/router/issues/7906)** (`ViewTransition` promise rejection handling) · **[Zutron](https://github.com/goosewobbler/zutron/pull/67)** (Electron `WebContentsView` state sync).
- **Agent Runtimes & Rust FFI/Async** · **[assistant-ui](https://github.com/assistant-ui/assistant-ui/pull/597)** (5 merged PRs: local streaming, thread import/export, reset) · **[Agent Squad](https://github.com/2FastLabs/agent-squad/pull/111)** (5 merged PRs: `libsql`/SQLite conversation storage & classifiers) · **[boltffi](https://github.com/boltffi/boltffi/pull/249)** (Android JNI sync-callback load-crash fix) · **[smol-rs/polling](https://github.com/smol-rs/polling/pull/272)** (Windows IOCP `SeqCst` wakeup race).

### Core stack

- **Languages** · Rust · TypeScript · JavaScript (ESNext) · C / C++ / Objective-C++ · Swift · Python · Go
- **Client, Browser & UI** · Chromium / CEF · VS Code Forks · Electron · Tauri · `nsh` · SwiftUI · React 19 · SolidJS · Svelte 5 · Tailwind CSS · Custom TUI Renderers
- **Compilers, Tooling & Infra** · OXC · LLVM / MLIR · Vite / Rolldown · Bun · Node.js · Cloudflare Workers (R2 / DO / D1) · PostgreSQL / `pgvector` · SQLite · Linux / Windows / macOS APIs

[![Visit the portfolio](https://img.shields.io/badge/Portfolio-272b30?style=flat-square)](https://rajaniraiyn.dev) [![LinkedIn](https://img.shields.io/badge/LinkedIn-272b30?style=flat-square)](https://www.linkedin.com/in/rajaniraiyn/) [![X](https://img.shields.io/badge/X-272b30?style=flat-square)](https://x.com/rajaniraiyn) [![DEV](https://img.shields.io/badge/DEV-272b30?style=flat-square)](https://dev.to/rajaniraiyn) [![Say hello by email](https://img.shields.io/badge/Say_hello-b9472c?style=flat-square)](mailto:rajaniraiyn@gmail.com)
