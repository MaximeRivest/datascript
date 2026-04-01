# DataScript Language Specification

**Version:** 0.1 (Draft)
**Date:** 2026-03-31
**Status:** Design phase — pre-implementation

---

## Table of Contents

1. [Vision](#1-vision)
2. [Ecosystem Architecture](#2-ecosystem-architecture)
3. [The Three Tiers](#3-the-three-tiers)
4. [Core Engine](#4-core-engine)
5. [Language Design](#5-language-design)
6. [Standard Library](#6-standard-library)
7. [Storage & File System](#7-storage--file-system)
8. [Compute Substrate](#8-compute-substrate)
9. [Networking](#9-networking)
10. [UI & DOM](#10-ui--dom)
11. [AI & Model Inference](#11-ai--model-inference)
12. [Developer Tooling](#12-developer-tooling)
13. [Deployment & Distribution](#13-deployment--distribution)
14. [Security & Privacy](#14-security--privacy)
15. [Performance Budget](#15-performance-budget)
16. [Implementation Plan](#16-implementation-plan)
17. [Proven Technical Foundation](#17-proven-technical-foundation)
18. [Demo Applications](#18-demo-applications)

---

## 1. Vision

DataScript is a **Julia-flavored programming language** that runs entirely in the browser via WebAssembly. It is designed to **replace the HTML/CSS/JS stack** for a class of applications where:

- Compute should happen on the user's machine (privacy, cost, latency)
- Data should stay local (regulatory compliance, ownership)
- Distribution should be frictionless (just a URL — no install)
- Developers should write content and logic, not fight toolchains

### Core Thesis

> The browser is the universal runtime. The visitor's hardware is the compute. The developer just serves text files.

DataScript inverts the economics of web applications:

| Traditional Web | DataScript |
|---|---|
| Server does the compute | Visitor's CPU/GPU does the compute |
| Data lives in the cloud | Data lives on the visitor's machine |
| Developer pays for scale | Developer pays for static hosting only |
| Users install native apps for power | Users open a URL for power |
| HTML + CSS + JS + framework + build tools | `.ds` + `.md`/`.typst` |

### What DataScript Is NOT

- It is not a framework on top of JavaScript
- It is not a compile-to-JS language (like TypeScript or CoffeeScript)
- It is not limited to data science (it replaces the full web authoring stack)
- It is not a port of Julia (it is a new language inspired by Julia's syntax)
- It is not a cloud platform (it is anti-cloud by design — compute stays local)

---

## 2. Ecosystem Architecture

DataScript is not just a language. It is a **complete platform** comprising:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DataScript Ecosystem                         │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────┐  │
│  │ Language  │  │ Standard │  │ Developer│  │ Distribution  │  │
│  │ Engine   │  │ Library  │  │ Tooling  │  │ Layer         │  │
│  │          │  │          │  │          │  │               │  │
│  │ Compiler │  │ Vault    │  │ DevTools │  │ CDN           │  │
│  │ JIT      │  │ Bank     │  │ Extension│  │ CLI           │  │
│  │ Parser   │  │ UI/DOM   │  │ Vite     │  │ Hosting       │  │
│  │ Emitter  │  │ Network  │  │ Plugin   │  │ Edge Inject   │  │
│  │          │  │ AI       │  │          │  │               │  │
│  └──────────┘  │ Compute  │  └──────────┘  └───────────────┘  │
│                │ Plot     │                                    │
│                │ Style    │                                    │
│                │ Layout   │                                    │
│                │ Router   │                                    │
│                │ Auth     │                                    │
│                │ Audit    │                                    │
│                │ Sync     │                                    │
│                │ Crypto   │                                    │
│                └──────────┘                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. The Three Tiers

Every design decision must satisfy all three tiers simultaneously.

### Tier 1: Language Creator (Us)

**Goal:** Build the engine, tooling, and standard library that enable the other two tiers.

**Artifacts we produce:**
- `engine.wasm` — the ~1.5 MB Julia-flavored compiler (Rust → Wasm)
- `bridge.js` — the JS glue for WebGPU, OPFS, DOM Command Queue, Workers
- Standard library modules (`.ds` files)
- DevTools browser extension
- CLI tool (`mylang` / `datascript`)
- CDN-hosted runtime
- Optional: `pages.datascript.org` hosting service
- Optional: thin signaling server for P2P features

### Tier 2: App Developer (Users of our language)

**Goal:** Build powerful apps (blogs, data tools, lab instruments, AI products) without touching JavaScript, HTML, or CSS.

**Their experience:**
- Write `.ds` files for logic, layout, routing, interactivity
- Write `.md` or `.typst` files for content
- No `npm`, no `node_modules`, no `package.json`, no `webpack.config.js`
- Zero build step in development (JIT in browser)
- One CLI command to publish (`datascript publish`)
- Or zero CLI: just push files to `pages.datascript.org`

**What they never see:**
- `index.html` (auto-generated or edge-injected)
- `sw.js` / `manifest.json` (auto-generated)
- JavaScript, CSS, or Wasm bytes

### Tier 3: End User (Visitor / consumer of apps built with DataScript)

**Goal:** Use powerful applications that "just work."

**Three consumption levels (progressive enhancement):**

| Level | Friction | Capabilities |
|---|---|---|
| **URL only** | Zero — click a link | Full app, OPFS storage, WebGPU compute. File access requires picker per session. |
| **PWA installed** | One click | Persistent file permissions (zero popups), offline, taskbar/dock, file associations (`.ds`, `.md`). |
| **Extension installed** | Web Store install | Global language availability, DevTools REPL, optional native daemon for full OS access. |

**The baseline (URL only) must be complete and delightful on its own.** PWA and extension are optional upgrades.

---

## 4. Core Engine

### 4.1 Architecture

The engine is a **custom compiler** written in Rust, compiled to WebAssembly. It is NOT a port of Julia or LLVM.

```
Source Text (.ds)
    │
    ▼
┌──────────┐
│  Lexer   │  Tokenizes Julia-flavored syntax
└────┬─────┘
     │
     ▼
┌──────────┐
│  Parser  │  Builds AST (Abstract Syntax Tree)
└────┬─────┘
     │
     ▼
┌──────────┐
│ Semantic │  Type checking, scope resolution, dispatch resolution
│ Analyzer │
└────┬─────┘
     │
     ▼
┌──────────┐
│   Wasm   │  Emits raw WebAssembly bytecodes directly
│  Emitter │  (No LLVM intermediate — single-pass or two-pass)
└────┬─────┘
     │
     ▼
  .wasm binary → WebAssembly.instantiate()
```

### 4.2 Why Not LLVM

| Factor | LLVM-based (actual Julia) | Custom emitter (DataScript) |
|---|---|---|
| Payload size | 30–50 MB | ~1.5 MB |
| First-run JIT latency | Seconds (LLVM optimization passes) | Milliseconds |
| Startup time | Heavy | Instant |
| Targets | All CPU architectures | Wasm only (one target) |
| GC | Ships its own GC | Uses browser's GC via WasmGC |

### 4.3 JIT Compilation (Interactive Mode)

When a developer types code in the DevTools REPL or a notebook cell:

1. Engine parses text → AST
2. Engine emits new Wasm bytes into memory
3. JS bridge calls `WebAssembly.instantiate(bytes)` — browser compiles to native machine code
4. Function executes at near-C++ speed
5. Compiled module is cached — subsequent calls skip parsing/emission

This gives the **interactive feel of Python** with the **execution speed of C++**.

**First-run penalty:** ~15ms (parse + emit + instantiate)
**Subsequent runs:** ~0.1ms (cached native code)

### 4.4 AOT Compilation (Production Mode)

For production deployment:

```bash
datascript build src/ --output dist/ --optimize
```

- Compiles all `.ds` files into a single optimized `.wasm` binary
- Tree-shakes unused standard library modules
- Strips the parser/emitter from the payload (no longer needed)
- Auto-generates `index.html`, `sw.js`, `manifest.json`

### 4.5 WasmGC Integration

DataScript does not ship a garbage collector. Structs, arrays, and closures compile to **WasmGC reference types**, delegating memory management to the browser's highly optimized V8/SpiderMonkey GC.

**Supported since:** Chrome 119, Firefox 120, Safari 18.2 (all shipped by late 2024).

### 4.6 Engine Size Budget

| Component | Target Size |
|---|---|
| Lexer + Parser | ~200 KB |
| Semantic Analyzer | ~300 KB |
| Wasm Emitter | ~400 KB |
| Standard Library bridge stubs | ~200 KB |
| Overhead (Rust runtime, allocator) | ~400 KB |
| **Total engine.wasm** | **~1.5 MB** |

---

## 5. Language Design

### 5.1 Syntax

DataScript uses Julia-inspired syntax with adaptations for the web platform:

- **Multiple dispatch** as the core paradigm
- **`do` blocks** for closures/callbacks (eliminates callback hell)
- **`!` convention** for mutating functions (`write!`, `append!`, `set_text!`)
- **Symbols** (`:local`, `:documents`, `:webgpu`) for lightweight configuration
- **Macros** (`@shortcut`, `@elapsed`) for metaprogramming
- **Module system** (`module`, `using`, `import`, `export`)
- **String interpolation** (`"Hello $name"`, `"Result: $(x + y)"`)
- **Keyword arguments** (`mount(:os_folder; start_in = :documents)`)

### 5.2 Type System

DataScript uses **gradual typing** — code can be written dynamically for prototyping and progressively typed for performance:

```julia
# Dynamic (valid, slower)
x = 42
y = "hello"

# Typed (valid, faster — compiler emits tighter Wasm)
x::Int64 = 42
y::String = "hello"

# Function signatures
function add(a::Float64, b::Float64)::Float64
    a + b
end

# Generic (multiple dispatch)
function process(data::DataFrame)
    # ...
end
function process(data::Image)
    # ...
end
```

### 5.3 Async Model

DataScript hides the browser's asynchronous nature. Code reads synchronously, but the engine cooperatively yields to the browser event loop between operations:

```julia
# This looks synchronous but never blocks the browser thread.
# Under the hood, the engine yields at I/O boundaries.
file = read(vault, "data.csv")        # Yields while reading
model = AI.load_model("model.gguf")   # Yields while downloading
result = AI.generate(model, prompt)    # Yields while inferring
write!(vault, "out.txt", result)       # Yields while writing
```

No `async`, no `await`, no `.then()`, no `Promise`. The developer writes flat, top-down code.

### 5.4 Example: Complete DataScript Program

```julia
module MyApp

using WebNative: UI, Vault, Polars, Plot, Layout, Style, Router

Style.apply!(Style.theme(font = "Inter", mode = :dark))

posts = Vault.mount(:local, "./posts")

Layout.page!(:app) do
    Layout.nav!(["Home" => "/", "Data" => "/data"])
    Layout.main!(Router.outlet())
end

Router.route("/") do
    for post in Vault.list(posts, ext = ".md")
        UI.link!(post.stem, href = "/post/$(post.stem)")
    end
end

Router.route("/data") do
    UI.drop_zone!("Drop .csv") do file
        df = Polars.read_csv(file)
        UI.table!(df; sortable = true)
        Plot.scatter!(df; x = 1, y = 2)
    end
end

end # module
```

---

## 6. Standard Library

All standard library modules live under the `WebNative` namespace. Each module is a thin wrapper around browser APIs, exposed through the JS bridge.

### 6.1 Module Overview

| Module | Purpose | Browser API underneath |
|---|---|---|
| `Vault` | File storage (local + OS) | OPFS, File System Access API |
| `Bank` | Large memory allocation | SharedArrayBuffer, WebAssembly.Memory |
| `UI` | DOM element creation & manipulation | DOM API via Command Queue |
| `DOM` | Low-level DOM access | DOM API via Handle Table |
| `Layout` | Page structure (header, sidebar, main) | CSS Grid/Flexbox via Command Queue |
| `Style` | Theming & visual design | CSS Custom Properties |
| `Router` | Client-side routing | History API |
| `Plot` | Data visualization | Canvas/WebGPU |
| `Network` | P2P tunnels, HTTP | WebRTC, Fetch API |
| `Compute` | Distributed workers + graduated resource overflow | Web Workers, HTTP/WebSocket (cloud) |
| `WebGPU` | GPU compute & rendering | WebGPU API |
| `AI` | Model loading, inference | WebGPU + OPFS + Shard Bank |
| `Ingest` | File parsing (Parquet, CSV, FCS, etc.) | DuckDB-Wasm |
| `Polars` | DataFrame operations | Polars-Wasm |
| `Image` | Image loading, processing, WSI viewing | Canvas, WebGPU, File System Access |
| `Video` | Video loading, frame processing | HTMLVideoElement, Canvas |
| `Media` | Microphone, camera | MediaDevices API |
| `Markdown` | Markdown parsing & rendering | Custom parser → Command Queue |
| `Typst` | Typst parsing & rendering | Typst-Wasm → Command Queue |
| `Sync` | CRDT sync, snapshots | Custom CRDT + WebRTC |
| `Crypto` | Encryption, key derivation | Web Crypto API |
| `Auth` | Authentication, roles | OIDC/SAML, custom |
| `Audit` | Action logging | Vault (local storage) |
| `Stats` | Statistical functions | Polars + custom Wasm kernels |
| `System` | Environment detection, PWA, extension | Various browser APIs |
| `Window` | Keyboard shortcuts, close handling | DOM events |
| `Notebook` | Jupyter-like cell execution | JIT + UI |
| `Sheet` | Spreadsheet engine | Virtual scroll + JIT formulas |
| `Canvas` | Drawing, annotation | Canvas API, WebGPU |
| `Physics` | Physics simulation | Custom Wasm + WebGPU |

### 6.2 Vault (Storage)

The unified file storage API. Handles both browser-sandboxed storage (OPFS) and real OS folders (File System Access API).

```julia
using WebNative: Vault, read, write!

# --- OPFS (zero-click, high-speed, sandboxed) ---
cache = Vault.mount(:local)                    # Silent, instant
cache = Vault.mount(:local, "./subpath")       # Scoped to app path
write!(cache, "notes/daily.md", "Hello")
content = read(cache, "notes/daily.md")

# --- OS Folder (1-click per session, or zero-click if PWA) ---
docs = Vault.mount(:os_folder;
    prompt = "Select a folder for your data",
    start_in = :documents,                     # Pre-navigate OS picker
    create_if_missing = "MyApp"                # Auto-create subfolder
)
write!(docs, "export.csv", data)

# --- Auto-sync (OPFS ↔ OS folder) ---
Vault.sync!(cache, docs;
    interval = Minute(5),
    sync_on_close = true
)

# --- File operations ---
Vault.list(vault; ext = ".md")                 # List files
Vault.list(vault; recursive = true)            # Recursive
Vault.exists(vault, "file.txt")                # Check existence
Vault.delete!(vault, "old.txt")                # Delete
Vault.ensure_dir!(vault, "subdir/nested")      # Create directories

# --- Persistence guarantee ---
Vault.ensure_persistent!()                     # navigator.storage.persist()
# Chrome: auto-granted if user engages with the site
# Firefox: one-time popup
# PWA: always granted
```

**Security model:** OS folder access is chroot-sandboxed. The engine can only access the selected folder and its descendants. It cannot traverse upward (`../`). The browser blacklists system directories.

**Permission lifecycle:**
- URL-only visitor: 1-click "Allow" per session for OS folders. Zero clicks for OPFS.
- PWA-installed user: Zero clicks for everything (persistent permissions).

### 6.3 Bank (Memory Substrate)

Manages multi-gigabyte shared memory for heavy compute workloads.

```julia
using WebNative: Bank, allocate

# CPU shard bank (SharedArrayBuffer shards, 256 MiB each)
cpu_bank = allocate(Bank, :cpu; target = 12GiB, shard_size = 256MiB)

# GPU buffer bank (WebGPU storage buffers, up to 4 GiB each)
gpu_bank = allocate(Bank, :gpu; target = 22GiB)

# Query usage
Bank.used(cpu_bank)         # Bytes currently used
Bank.capacity(cpu_bank)     # Total allocated
Bank.available(cpu_bank)    # Remaining

# The engine handles:
# - Automatic sharding to bypass Wasm 4 GiB linear memory limit
# - SharedArrayBuffer allocation with COOP/COEP headers
# - WebGPU maxBufferSize chunking
# - Memory mapping for zero-copy Rust/Wasm access
```

### 6.4 UI & DOM

DOM manipulation through a high-performance Command Queue.

```julia
using WebNative: UI, DOM

# Create elements (queued in Wasm memory, flushed in batch)
btn = UI.button!("Click me", id = "my-btn")
div = UI.div!(class = "card") do
    UI.h2!("Title")
    UI.text!("Content")
end

# Event handling (via do blocks — no callbacks)
UI.on_click!(btn) do event
    UI.set_text!(btn, "Clicked!")
    UI.add_class!(div, "active")
end

# Update existing elements
UI.update!("my-btn") do
    UI.set_text!("New text")
end

# Common patterns
UI.toast("Message")                           # Toast notification
UI.modal!("Title") do ... end                 # Modal dialog
UI.drop_zone!("Drop files") do file ... end   # Drag & drop
UI.table!(dataframe; sortable = true)         # Data table
UI.progress!("Loading...") do p ... end       # Progress bar

# Clipboard
UI.copy_to_clipboard!(text)

# Visibility
UI.show!(id)
UI.hide!(id)
```

**Architecture:** The Command Queue batches all DOM mutations in Wasm linear memory. At the end of each execution frame, the JS bridge reads the queue and applies all changes in a single `requestAnimationFrame` callback. This prevents layout thrashing.

**Handle Table:** Wasm holds integer IDs referencing JS DOM objects. The JS bridge maintains `const handles = []` where `handles[id] = realDomNode`. To Wasm, the integer *is* the pointer.

### 6.5 Layout & Style

Replaces HTML structure and CSS.

```julia
using WebNative: Layout, Style

# Theming (replaces CSS files)
Style.apply!(Style.theme(
    font = "Inter",                         # Or tuple: (body = "Inter", code = "JetBrains Mono")
    colors = (primary = "#1a1a2e", accent = "#e94560"),
    spacing = :comfortable,                 # :compact, :comfortable, :reading
    mode = :dark                            # :light, :dark, :auto
))

# Page layout (replaces HTML boilerplate)
Layout.page!(:app) do
    Layout.header!("Title") do ... end
    Layout.nav!([...])
    Layout.sidebar!() do ... end
    Layout.main!(content)
    Layout.footer!("© 2026")
end

# Split layouts
Layout.split!(ratio = 0.65) do
    left_content()
    right_content()
end

# Tabs
Layout.tabs!(["Tab 1", "Tab 2", "Tab 3"])
```

### 6.6 Router

Client-side routing for multi-page apps.

```julia
using WebNative: Router

Router.route("/") do
    render_home()
end

Router.route("/post/:slug") do slug
    render_post(slug)
end

Router.route("/data/:dataset/:view") do dataset, view
    render_data_view(dataset, view)
end

Router.navigate!("/post/hello-world")
```

### 6.7 Network (P2P)

WebRTC abstracted into three functions.

```julia
using WebNative: Network

# --- Create a room (generates short code) ---
room = Network.P2P.create_room()
# room.short_code == "ABCD-1234"

# --- Join a room ---
peer = Network.P2P.connect("ABCD-1234")

# --- Send data (direct encrypted tunnel, bypasses server) ---
send!(peer, :file, file_bytes)
send!(peer, :message, "hello")
send!(peer, :snapshot, data_summary)

# --- Receive ---
Network.P2P.on_receive!(peer, :file) do file_data
    write!(vault, file_data.name, file_data.bytes)
end

# --- Remote node access (lab workstation pattern) ---
node = Network.Remote.serve!(name = "lab-gpu"; auth = auth_config)
lab = Network.Remote.connect("lab-gpu"; auth = credentials)
result = Network.Remote.query(lab, "SELECT * FROM data WHERE ...")
```

**Infrastructure:** The only server-side component is a **thin signaling server** (~100 LOC) that routes WebRTC handshakes (SDP offers/answers). It sees zero application data. Cost: ~$5/month on any VPS.

### 6.8 AI (Model Inference)

Load and run AI models entirely on the visitor's hardware.

```julia
using WebNative: AI, WebGPU, Bank

# Load a model (downloaded once, cached in OPFS permanently)
model = AI.load_model("https://models.cdn.org/llama-7b-q4.gguf";
    backend = :webgpu,          # Run on GPU
    cache = :persistent,        # Cache in OPFS
    vram = allocate(Bank, :gpu; target = 8GiB)
)

# Text generation (streaming)
response = AI.generate(model, messages; stream = true, max_tokens = 2048)
AI.on_token!(response) do token
    UI.append_stream!(output, token)
end

# Speech-to-text
text = AI.transcribe(model, audio_bytes)

# Text-to-speech
audio = AI.speak(model, text)

# Image segmentation
masks = AI.segment(model, image; tile_size = 1024)

# Object detection
detections = AI.detect(model, image; nms_threshold = 0.5)

# Pose estimation
keypoints = AI.pose_estimate(model, frame; skeleton = skeleton_def)

# Model info
AI.is_loaded(model)
AI.download_progress(model)
AI.model_info(model)  # name, params, vram_used
```

**Economic model:** The model file lives on a shared CDN (or the developer's server). It downloads once to the visitor's OPFS. All inference runs on the visitor's GPU. The developer pays $0 for AI compute.

### 6.9 Compute (Distributed Workers)

Run parallel workloads across Web Workers.

```julia
using WebNative: Compute

# Distribute a computation across workers
result = Compute.distribute(manifest; workers = 4) do chunk
    sum(chunk.feature_a)
end

# Background tasks (don't block UI)
Compute.background!() do
    for item in large_collection
        process(item)
    end
end
```

### 6.10 Graduated Resources (Local→Cloud Overflow)

The unified resource graduation system. The developer writes logic once; the runtime probes the user's hardware and transparently routes each operation to the optimal tier — local, hybrid, or cloud — across GPU, RAM, and storage independently.

#### Design Principles

1. **Local-first always.** Cloud is the fallback, not the default.
2. **Never silent.** The user always knows when data leaves their machine.
3. **Per-dimension independence.** A user might have great GPU (local) + low RAM (cloud overflow) + plenty of storage (local). Each dimension graduates separately.
4. **Same code everywhere.** The developer does NOT write `if local ... else cloud`. They write standard DataScript. The runtime routes.
5. **Graceful degradation.** If the user declines cloud AND local can't handle it, the app still works — at lower quality/precision/sample size.
6. **Cost transparency.** Show estimated cost BEFORE running. Free tier for light usage.
7. **Revocable consent.** User can change cloud permissions at any time.
8. **Audit trail.** Every data movement is logged. "Which data touched the cloud?" is always answerable.

#### Configuration

```julia
using WebNative: Compute

Compute.graduated!(
    # --- GPU ---
    gpu = (
        tiers = [
            (when = Compute.probe(:gpu_vram) >= 8GiB,  mode = :local),
            (when = Compute.probe(:gpu_vram) >= 2GiB,  mode = :hybrid,
             local = [:inference_small, :rendering],
             remote = [:inference_large, :training]),
            (when = true,                               mode = :remote)
        ],
        degrade = (strategy = :lower_precision,
                   notify = "Using lighter models for your hardware.")
    ),

    # --- RAM ---
    ram = (
        tiers = [
            (when = Compute.probe(:available_ram) >= 12GiB, mode = :local),
            (when = Compute.probe(:available_ram) >= 4GiB,  mode = :hybrid,
             local_budget = Compute.probe(:available_ram) * 0.6,
             overflow = :remote, strategy = :lru),
            (when = true,                                    mode = :remote)
        ],
        degrade = (strategy = :sample, sample_size = 1_000_000,
                   notify = "Analyzing a 1M-row sample. Full analysis requires more memory.")
    ),

    # --- Storage ---
    storage = (
        tiers = [
            (when = Compute.probe(:storage_available) >= 20GiB, mode = :local),
            (when = Compute.probe(:storage_available) >= 2GiB,  mode = :hybrid,
             local_cache = Compute.probe(:storage_available) * 0.5,
             overflow = :stream, eviction = :lru),
            (when = true,                                        mode = :stream)
        ],
        degrade = (strategy = :reduce_resolution,
                   notify = "Loading lower-resolution data to fit local storage.")
    ),

    # --- Remote endpoint ---
    remote = (
        endpoint = "https://compute.myapp.com/api/v1",
        auth = :app_token
    ),

    # --- User consent (REQUIRED) ---
    consent = (
        message = "Some operations need more resources than your device has.",
        privacy = (
            gpu = "Inputs are processed and immediately deleted.",
            ram = "Data chunks are encrypted in transit and not persisted.",
            storage = "Reference databases are public data."
        ),
        remember = true,
        granular = true,       # User can approve GPU/RAM/storage separately
        revocable = true,
        decline_fallback = :degrade
    ),

    # --- Cost transparency ---
    billing = (
        model = :usage,        # :free, :usage, :subscription
        estimate_before_run = true,
        free_tier = (gpu = Minute(10), ram = GiB(2) * Hour(1), storage = GiB(5)),
        rates = (gpu = 0.03, ram = 0.005, storage = 0.01),  # $/unit
        currency = :usd
    )
)
```

#### Transparent Execution

The developer uses standard APIs. The runtime routes based on the graduated config:

```julia
# allocate() respects RAM graduation:
# - Local tier: creates local Shard Bank
# - Hybrid tier: local bank + cloud overflow (LRU eviction)
# - Remote tier: thin proxy to cloud-side bank
bank = allocate(Bank, :cpu; target = 12GiB)

# AI.load_model() respects GPU graduation:
# - Local tier: downloads to OPFS, loads to local GPU
# - Hybrid tier: small models local, large models remote
# - Remote tier: model stays on cloud, inference is RPC
model = AI.load_model("model.gguf"; backend = :auto)

# Vault.mount(:graduated) respects Storage graduation:
# - Local tier: full OPFS cache
# - Hybrid tier: hot data cached, cold data streamed
# - Stream tier: everything streamed on-demand
vault = Vault.mount(:graduated;
    local_path = "cache/",
    remote_prefix = "s3://mybucket/data/"
)

# Compute.run! routes the workload:
result = Compute.run!(:inference_large) do
    AI.predict_batch(model, data)
end
# If GPU is :local → runs on local GPU
# If GPU is :hybrid and :inference_large is a remote task → RPC to cloud
# If GPU is :remote → RPC to cloud
# If user declined cloud → falls back to :lower_precision locally
```

#### User-Facing UI Components

```julia
# Resource dashboard (shows current tier per dimension)
Compute.resource_dashboard!()
# GPU:     🖥️ Local (RTX 3090, 23 GiB VRAM) — FREE
# RAM:     ☁️ Cloud overflow (need 30 GiB, have 8 GiB) — est. $0.45
# Storage: 🔀 Hybrid (5 GiB cached, 10 GiB streaming) — FREE

# Cost preview before expensive operation
Compute.resource_preview!(:gwas;
    gpu = "Matrix operations", ram = "30 GiB genotype matrix", storage = "15 GiB references"
)

# Status badge (auto-updates, lives in header)
Compute.status_badge!()

# Consent settings (user controls)
Compute.consent_settings!()

# Usage/billing dashboard
Compute.usage_dashboard!()

# Data locality audit
Compute.locality_audit!()
# ✅ patient.vcf — LOCAL ONLY (never sent to cloud)
# ✅ clinvar.parquet — STREAMED (public reference data)
# ✅ genotypes.bed — LOCAL + CLOUD OVERFLOW (encrypted in transit)

# Hardware summary
Compute.hardware_summary!()
```

#### Degradation Strategies

When the user declines cloud AND local resources are insufficient:

| Strategy | What it does | Good for |
|---|---|---|
| `:lower_precision` | Use quantized/smaller models | AI inference |
| `:sample` | Process a statistical sample | Large dataset analysis |
| `:reduce_resolution` | Lower-res images, fewer features | Imaging, genomics |
| `:paginate` | Process in sequential chunks | Memory-constrained |
| `:notify_only` | Tell user what's needed, don't run | Expensive operations |
| `:queue` | Save job, run when resources free up | Batch processing |

#### Remote Endpoint Protocol

The cloud endpoint is a standard HTTP/WebSocket API that the developer hosts. DataScript provides a server-side SDK to make this trivial:

```julia
# Server-side (Node.js / Python / Rust — not DataScript)
# datascript-server SDK handles:
# - Authentication (validates app tokens)
# - Wasm execution (runs the same DataScript code server-side)
# - Bank management (cloud-side Shard Bank)
# - GPU dispatch (cloud-side WebGPU or CUDA)
# - Streaming results back to the client
# - Billing metering
# - Data lifecycle (process and delete, never persist)
```

The key architectural insight: because DataScript compiles to Wasm, the **same compiled code** can run on the client's browser OR on the server's Wasm runtime. The developer doesn't maintain two codebases.

### 6.11 Ingest (Data Loading)

DuckDB-Wasm for file parsing and SQL.

```julia
using WebNative: Ingest, Bank

bank = allocate(Bank, :cpu; target = 12GiB)

# Route file data into the Shard Bank via DuckDB-Wasm
manifest = Ingest.route!(file, bank) do db
    query(db, "SELECT * FROM parquet_scan('file.parquet')")
end

# Cached references (download once, cache in OPFS)
ref = Ingest.cached_reference!("https://data.org/reference.parquet";
    cache = :persistent, bank = bank)

# Specialized parsers
events = Ingest.read_fcs(file; bank = bank)     # Flow cytometry
```

### 6.12 Polars (DataFrames)

Browser-native Polars via Wasm.

```julia
using WebNative: Polars

# From manifest (Shard Bank data)
df = Polars.dataframe(manifest; strategy = :arena)  # or :chunked_shim

# From files
df = Polars.read_csv(file)
df = Polars.read_auto(file)  # Auto-detect format

# Operations
filtered = filter(df, :(revenue > 10_000))
grouped = Polars.group_by(df, :category) |> Polars.agg(:(mean(value)))
joined = Polars.join(df1, df2; on = [:key], how = :left)
result = Polars.sql(df, "SELECT * FROM self WHERE x > 10")

# Export
Polars.to_csv(df)
Polars.to_parquet(df)
```

**Arena vs. Chunked Shim:** Based on the experiments in the technical foundation (see §17), Polars performs best when consuming contiguous ownership-transfer arenas. The `:arena` strategy copies data from the Shard Bank into Polars-friendly contiguous buffers. The `:chunked_shim` strategy is a thinner alternative that feeds segmented bank chunks directly but runs ~1.7× slower.

### 6.13 System (Environment & PWA)

```julia
using WebNative: System

# Environment detection
System.is_dev_mode()               # Running on localhost?
System.is_installed_pwa()          # Is the app installed?
System.is_installable_pwa()        # Can the app be installed?
System.has_extension()             # Is the DataScript extension present?
System.hostname()                  # Machine name
System.is_local_network()          # On LAN?

# PWA installation
System.prompt_pwa_install()        # Trigger native install prompt

# Anti-throttling (keeps background tabs alive)
System.prevent_throttling!(mode = :background_heavy)
# Uses Document Picture-in-Picture + Wake Lock
# Proven: 10 minutes, zero missed heartbeats (see §17, Experiment 4)

# Storage info
System.storage_quota()             # Max bytes allowed
System.storage_used()              # Bytes currently used
```

### 6.14 Window (Events & Shortcuts)

```julia
using WebNative: Window

# Keyboard shortcuts (intercepts browser defaults, provides user gesture)
Window.@shortcut "ctrl+s" begin
    save_file!()
end

Window.@shortcut "ctrl+enter" begin
    run_query!()
end

# Tab close handling
Window.on_close() do event
    if has_unsaved_changes
        Window.prevent!(event, "Unsaved changes. Leave anyway?")
    end
end
```

### 6.15 Markdown & Typst

```julia
using WebNative: Markdown, Typst

# Parse and render Markdown
content = Markdown.render!(raw_text)
meta = Markdown.frontmatter(raw_text)  # YAML frontmatter

# Parse and render Typst
content = Typst.render!(raw_text)
meta = Typst.frontmatter(raw_text)

# Embedded DataScript blocks in .md / .typst
# <ds-sim src="simulation.ds" />
# <ds-run kernel="analysis.ds" data="data.parquet" />
```

---

## 7. Storage & File System

### 7.1 Two Storage Backends

| Backend | API | Clicks | Speed | Visible to OS | Survives "Clear Data" |
|---|---|---|---|---|---|
| **OPFS** (Origin Private File System) | `Vault.mount(:local)` | 0 | Near-native | No (sandboxed) | No |
| **OS Folder** (File System Access API) | `Vault.mount(:os_folder)` | 1/session (0 if PWA) | Native | Yes (real files) | Yes |

### 7.2 OPFS Characteristics

- **Quota:** Up to 60% of total disk (Chrome), 50% of free space (Firefox), 20% of total disk (Safari)
- **Permission:** Silent — no popup
- **Persistence:** Best-effort by default. Call `Vault.ensure_persistent!()` for guaranteed persistence (one-time popup, or silent if high engagement / PWA)
- **Risk:** Browser's "Clear Site Data" destroys OPFS. The Vault.sync! API is the mitigation.

### 7.3 OS Folder Characteristics

- **Sandboxing:** Chroot — engine can only access the selected folder and descendants
- **Blacklist:** Browser blocks selection of system dirs, user root, browser dirs
- **Permission lifecycle:**
  - First visit: OS file picker dialog
  - Same session: all subsequent access is silent
  - New session (URL visitor): one-click "Allow" prompt
  - New session (PWA installed): zero clicks (persistent permissions, Chrome 120+)
- **Auto-creation:** `create_if_missing` parameter creates a subfolder silently after folder selection
- **`startIn` hint:** `:documents`, `:pictures`, `:downloads`, `:desktop` — pre-navigates the OS picker

### 7.4 The Auto-Sync Pattern

Recommended architecture: use OPFS as hot cache, OS folder as cold backup.

```julia
cache = Vault.mount(:local)
backup = Vault.mount(:os_folder; start_in = :documents)
Vault.sync!(cache, backup; interval = Minute(5), sync_on_close = true)
```

The sync engine runs in a Web Worker. It writes **raw files** (not zips) to the OS folder. The user can see their notes as `.md` files in Finder/Explorer. If they clear browser data, the OS folder is untouched. On next visit, the engine detects empty OPFS + populated OS folder and restores automatically.

---

## 8. Compute Substrate

### 8.1 CPU: Shard Bank

Based on the proven experiments (§17), the browser's CPU memory substrate is a **sharded bank of SharedArrayBuffer / shared WebAssembly.Memory segments**.

**Why sharded:**
- A single Wasm linear memory tops out at 4 GiB (65,536 pages × 64 KiB)
- For 10 GiB+ workloads, sharding is an architectural requirement (Experiment 14)
- Demonstrated: 6 GiB retained bank (Experiment 3)

**Shard size:** 256 MiB default (tunable)

**Zero-copy Rust access:** Workers import shared `WebAssembly.Memory` segments and read/write directly. No serialization, no copying. (Experiment 7)

**COOP/COEP headers required:** The server must send `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` to enable SharedArrayBuffer.

### 8.2 GPU: WebGPU Buffer Bank

**Proven:** 23 GiB of verified compute-usable VRAM on a 24 GiB RTX 3090 (Experiment 19).

- `maxBufferSize`: 4 GiB per buffer
- `maxStorageBufferBindingSize`: 4 GiB per binding
- No browser-imposed VRAM ceiling above the hardware/driver limit
- Sharded bank pattern works identically to CPU (N × 256 MiB buffers)

### 8.3 Anti-Throttling

Long-running background workloads are protected via:
- **Document Picture-in-Picture:** Keeps the page "visible" to the browser
- **Wake Lock:** Prevents screen sleep

**Proven:** 10 minutes, 4 workers, 6 GiB bank, 1-second heartbeats, worst gap 1005ms (Experiment 4).

### 8.4 Data Pipeline Architecture

The recommended end-to-end pipeline (proven in Experiment 18):

```
Local File (.parquet, .csv, .vcf, ...)
    │
    ▼
DuckDB-Wasm (SQL scan + type extraction)
    │
    ▼
Typed Column Routing → Shard Bank (SharedArrayBuffer / Wasm.Memory)
    │
    ├──→ Live Worker Scans (zero-copy Rust kernels — hottest path)
    │
    └──→ Partition Arena → Polars (ownership transfer — DataFrame path)
```

---

## 9. Networking

### 9.1 P2P Data Tunnels (WebRTC)

Architecture:

```
Machine A ◄──── Direct Encrypted Tunnel ────► Machine B
    │                                              │
    └──── Handshake (SDP offer/answer) ────────────┘
                      │
              Thin Signaling Server
              (sees zero data)
```

The signaling server is the only infrastructure. It routes ~1 KB handshake messages. After connection, all data flows device-to-device over DTLS-encrypted WebRTC DataChannels.

### 9.2 Remote Access (Lab Pattern)

For scenarios where a workstation needs to be accessible from home:

**Lab side:** `Network.Remote.serve!()` registers the node with the signaling server and exposes specific capabilities (dashboard, file browser, query) while denying others (raw download).

**Home side:** `Network.Remote.connect()` establishes a P2P tunnel. The home browser can browse thumbnails, run queries, and check job status — but heavy compute stays on the lab GPU. Only metadata and small results traverse the tunnel.

**Tiers:**
1. **Snapshot sync:** Push a lightweight summary via P2P before leaving the lab
2. **Live remote view:** Lab stays alive (anti-throttled), home connects for live dashboard
3. **Always-on daemon:** Extension + native messaging daemon keeps workstation reachable even when browser is closed

### 9.3 Signaling Server

~100 LOC WebSocket relay. Responsibilities:
- Room creation (short codes)
- SDP offer/answer relay
- ICE candidate relay
- Authentication passthrough

Does NOT:
- Store any application data
- See any file contents
- Persist any state beyond active connections

---

## 10. UI & DOM

### 10.1 Command Queue Architecture

```
DataScript Code                    Wasm Linear Memory              JS Bridge
─────────────                      ──────────────────              ─────────
UI.button!("Hi")  ──→  Write command bytes:         ──→  Read queue on
UI.append!(div, btn)   [CREATE_ELEMENT, BUTTON, ...]     requestAnimationFrame
UI.set_text!(...)      [APPEND_CHILD, div_id, btn_id]    Apply all mutations
                       [SET_TEXT, id, ptr, len]           in single batch
                                                          │
                                                          ▼
                                                     Real DOM updated
                                                     (single reflow)
```

**Why not direct bindings:** Each Wasm→JS boundary crossing costs ~50ns. For 1,000 DOM updates, direct bindings = 1,000 crossings. Command Queue = 1 crossing with a binary buffer. Prevents layout thrashing.

### 10.2 Handle Table (Object Registry)

```javascript
// JS Bridge maintains:
const handles = [];  // handles[42] = <button> DOM element

// When Wasm says "create button", JS does:
const btn = document.createElement('button');
const id = handles.push(btn) - 1;  // id = 42
// Returns 42 to Wasm

// When Wasm says "set text on handle 42", JS does:
handles[42].textContent = "new text";
```

To DataScript, the integer ID *is* the element reference.

### 10.3 Event Flow (DOM → Wasm)

1. JS registers event listener on DOM element
2. User clicks button
3. JS catches event, extracts relevant data (target ID, coordinates, text)
4. JS writes event data into shared Wasm memory
5. JS calls Wasm event handler function
6. DataScript `do` block executes
7. Any DOM mutations queue up in the Command Queue
8. On return, JS flushes the queue

### 10.4 Performance

- **vs. Vanilla JS:** ~5–15% slower (the Command Queue overhead)
- **vs. React/Vue:** Roughly equal or slightly faster (both use virtual DOM batching)
- **Future:** WebIDL bindings for Wasm (proposal shelved indefinitely) would eliminate the JS intermediary. The current approach is future-proof and performs well today.

---

## 11. AI & Model Inference

### 11.1 Economic Model

```
Developer publishes:   Static site ($0–5/month hosting)
CDN hosts:             Model weights (shared across all sites using that model)
Visitor downloads:     Model once → cached in OPFS permanently
Visitor runs:          Inference on their own GPU

Developer's AI bill:   $0
```

### 11.2 Model Format

Target: GGUF (quantized models). The DataScript AI module includes a Wasm-compiled inference engine that:
- Loads quantized weights from OPFS
- Allocates KV cache in the GPU buffer bank
- Runs inference via WebGPU compute shaders
- Streams tokens back to the DataScript runtime

### 11.3 Supported Tasks (v1 Target)

| Task | Example Model | VRAM Required |
|---|---|---|
| Text generation (LLM) | Llama 7B Q4 | ~4 GB |
| Speech-to-text | Whisper 3B | ~2 GB |
| Text-to-speech | TTS 3B | ~2 GB |
| Image segmentation | Cellpose / U-Net | ~1 GB |
| Object detection | YOLO variants | ~1 GB |
| Pose estimation | DeepLabCut-style | ~1 GB |

### 11.4 VRAM Budget Validation

A 24 GiB GPU (RTX 3090/4090) provides ~23 GiB usable (Experiment 19). This is sufficient for:
- 7B LLM (4 GB weights) + 8 GB KV cache = 12 GB → fits
- Cellpose + TTS models simultaneously = ~4 GB → fits
- Model weights + working memory + compositor overhead → fits within 23 GiB

---

## 12. Developer Tooling

### 12.1 CLI (`datascript`)

```bash
datascript init                    # Scaffold a new project
datascript serve                   # Local dev server with COOP/COEP headers
datascript publish ./dist          # AOT compile + generate bootloader
datascript build src/app.ds        # Compile single file
```

`datascript serve` serves the project folder with:
- COOP/COEP headers (for SharedArrayBuffer)
- Live reload on `.ds` / `.md` / `.typst` file changes
- Auto-generated bootloader `index.html` (in memory, not written to disk)

### 12.2 DevTools Extension

A Chrome/Firefox extension that adds a **"DataScript" tab** to the F12 DevTools.

**Features:**
- **REPL console:** Type DataScript code, execute it via the page's Wasm engine, see results. DOM manipulation from the console works in real-time.
- **Scope inspector:** View DataScript variables and their types
- **Command Queue visualizer:** See batched DOM operations
- **Bank inspector:** View Shard Bank usage, manifests, partition layouts
- **Performance profiler:** Wasm execution times, GPU dispatch durations

**Architecture (Remote Control pattern):**
1. Developer types code in the DevTools panel
2. Extension sends code string via `chrome.devtools.inspectedWindow` → content script
3. Content script passes string to the page's Wasm engine
4. Wasm engine JIT-compiles and executes
5. DOM updates flush via Command Queue
6. Results sent back to DevTools panel for display

### 12.3 Dev Mode Smart Banners

When the engine detects `localhost`:
- If the extension is missing: show a dev-mode banner with link to download the `.zip` for "Load Unpacked"
- If the extension is present but outdated: show update prompt
- Configurable: `System.init(prompt_extension_install = true)`

### 12.4 Source Maps

The compiler generates standard source maps (`.map` files) mapping Wasm byte offsets to `.ds` source locations. This enables:
- Breakpoints in `.ds` files in the Chrome/Firefox Sources tab
- Step-through debugging of DataScript code
- Stack traces with `.ds` file names and line numbers

### 12.5 Custom Formatters

DevTools custom formatters (`window.devtoolsFormatters`) allow DataScript objects logged to the console to display as expandable, human-readable trees instead of raw Wasm memory pointers.

---

## 13. Deployment & Distribution

### 13.1 Engine Distribution

The DataScript engine (`engine.wasm` + `bridge.js`) is hosted on a global CDN:

```
https://cdn.datascript.org/v1/bridge.js
https://cdn.datascript.org/v1/engine.wasm
```

When any DataScript-powered site loads, the browser caches these files. Subsequent DataScript sites load instantly — the "runtime" is already installed.

### 13.2 App Deployment (Three Options)

#### Option A: `datascript publish` (one CLI command)

Developer's source:
```
my-app/
├── config.ds
├── posts/
│   └── hello.md
└── assets/
    └── photo.jpg
```

Run:
```bash
datascript publish ./dist
```

Output:
```
dist/
├── index.html          ← generated bootloader (5 lines)
├── sw.js               ← generated service worker
├── manifest.json       ← generated from config.ds metadata
├── config.ds           ← copied
├── posts/hello.md      ← copied
└── assets/photo.jpg    ← copied
```

Upload `dist/` to any static host.

#### Option B: Edge injection (zero tooling)

Deploy raw `.ds` + `.md` files to a static host configured with a ~20-line edge function (Cloudflare Worker, Netlify Edge Function) that:
- Injects the bootloader HTML for navigation requests
- Sets COOP/COEP headers
- Serves `.ds` and `.md` files as-is

The developer never generates or sees `index.html`.

#### Option C: `pages.datascript.org` (zero tooling, zero config)

```bash
git push datascript main
```

The hosting service handles everything: bootloader injection, headers, manifest generation, CDN, SSL.

### 13.3 The Bootloader

The minimal HTML that bootstraps the engine:

```html
<!DOCTYPE html>
<html><head>
<link rel="manifest" href="/manifest.json">
<script src="https://cdn.datascript.org/v1/bridge.js"></script>
</head><body>
<script>DataScript.boot();</script>
</body></html>
```

`DataScript.boot()`:
1. Fetches and instantiates `engine.wasm`
2. Looks for `config.ds` (or the `.ds` file specified in the URL)
3. JIT-compiles and executes it
4. The DataScript code takes over (creates layout, mounts storage, etc.)

### 13.4 COOP/COEP Headers

**Required** for SharedArrayBuffer (Shard Bank). Must be set by the server or edge function:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Resource-Policy: same-origin
```

### 13.5 PWA Generation

When the compiler encounters PWA-relevant metadata in `config.ds`:

```julia
System.App.configure!(
    name = "My App",
    short_name = "MyApp",
    icon = "assets/icon.png",
    theme_color = "#1a1a2e"
)
```

It auto-generates:
- `manifest.json` with name, icons, `file_handlers` for `.ds`/`.md`/`.typst`
- `sw.js` with offline caching strategy
- The `beforeinstallprompt` capture logic in `bridge.js`

### 13.6 File Associations

Via PWA `file_handlers`, installed DataScript apps can register as handlers for:

```json
{
    "file_handlers": [{
        "action": "/open",
        "accept": {
            "application/x-datascript": [".ds"],
            "text/markdown": [".md"],
            "text/x-typst": [".typst"]
        }
    }]
}
```

Users can double-click `.ds` files on their desktop to open them in the PWA.

**Browser support:** Chromium (desktop + Android). Not yet Safari/Firefox.

---

## 14. Security & Privacy

### 14.1 Core Principle

> Data stays on the user's machine unless the user explicitly sends it somewhere.

DataScript is **anti-cloud by default**. The standard architecture is:
- Compute: visitor's CPU/GPU
- Storage: visitor's OPFS / OS folder
- Networking: P2P (device-to-device, no server in the data path)

### 14.2 File System Sandboxing

- OS folder access is **chroot-sandboxed** to the selected directory
- Cannot traverse upward (`../`)
- Browser blacklists: root drive, system folders, user profile root, browser directories
- Even with full OPFS access, the app cannot see other origins' data

### 14.3 Extension Permissions

The DataScript browser extension requests:
- `activeTab` — access to the current tab (for DevTools integration)
- `storage` — for extension settings

It does NOT request:
- `<all_urls>` (no blanket web access)
- `nativeMessaging` (unless the user explicitly installs the daemon)

### 14.4 Audit Trail

For regulated environments (healthcare, genomics):

```julia
Auth.configure!(provider = :institutional_sso, roles = ...)
Audit.enable!(log_to = vault, track = [:logins, :queries, :downloads])
```

All remote actions are logged locally. Audit logs are stored in the Vault (never sent to a remote server).

### 14.5 Encryption

```julia
key = Crypto.derive_key(password; algorithm = :argon2id)
encrypted = Crypto.encrypt(data, key)
decrypted = Crypto.decrypt(encrypted, key)
```

Uses the Web Crypto API. Keys never leave Wasm memory. No custom cryptography — only browser-native primitives.

---

## 15. Performance Budget

### 15.1 Expected Performance vs. Native

| Domain | vs. Native C++/CUDA | vs. JavaScript |
|---|---|---|
| Pure CPU compute | 10–20% slower | 200–300% faster |
| DOM manipulation | N/A | 5–15% slower (Command Queue overhead) |
| GPU compute (WebGPU) | 15–30% slower (shader validation, memory clearing) | Astronomically faster than WebGL |
| Disk I/O (OPFS) | ~5% slower | 10–50× faster than IndexedDB |

### 15.2 Startup Time Budget

| Phase | Target |
|---|---|
| Engine download (first visit) | ~1.5 MB (CDN, compressed ~600 KB gzip) |
| Engine download (cached) | 0 ms |
| Engine instantiation | < 50 ms |
| JIT compile `config.ds` | < 100 ms |
| First meaningful paint | < 200 ms (from cache) |

### 15.3 Runtime Targets

| Operation | Target |
|---|---|
| JIT compile a function (first run) | < 15 ms |
| Execute cached function | < 0.1 ms |
| DOM update batch (100 mutations) | < 1 ms |
| Shard Bank allocation (12 GiB) | < 500 ms |
| Parquet ingest (6 GiB file → bank) | < 15 s |
| Polars query (38M rows, simple agg) | < 1 s |

---

## 16. Implementation Plan

### 16.1 Estimated Scope

| Component | Language | Est. LOC |
|---|---|---|
| Compiler core (lexer, parser, analyzer, emitter) | Rust | 6,000–8,000 |
| JS bridge (Command Queue, Handle Table, Worker manager, WebGPU bindings) | TypeScript | 2,500–4,000 |
| Standard library modules | DataScript | 3,000–5,000 |
| CLI tool | Rust/TS | 1,000–1,500 |
| DevTools extension | TS/HTML/CSS | 1,500–2,000 |
| **Total v1 MVT** | | **~14,000–20,500** |

### 16.2 Phased Roadmap

#### Phase 0: Compiler Bootstrap
- Lexer + Parser for core Julia-flavored syntax
- Wasm emitter (arithmetic, functions, control flow, strings)
- `DataScript.boot()` — load a `.ds` file and execute it
- **Milestone:** "Hello World" rendered in the browser from a `.ds` file

#### Phase 1: Core Platform
- Vault (OPFS + File System Access)
- UI module (Command Queue, Handle Table, basic elements)
- Layout + Style + Router
- Markdown rendering
- `datascript serve` with COOP/COEP headers
- **Milestone:** A functional blog built with `.ds` + `.md` files

#### Phase 2: Data Engine
- Bank (SharedArrayBuffer shard bank)
- Ingest (DuckDB-Wasm integration)
- Polars (Wasm integration, arena/shim strategies)
- Compute (Web Worker distribution)
- Plot (basic charts)
- **Milestone:** Drop a 6 GiB Parquet file, query it with SQL, see results

#### Phase 3: GPU & AI
- WebGPU buffer bank
- AI module (model loading, GGUF inference, OPFS caching)
- WebGPU compute shader dispatch
- Anti-throttling (PiP + Wake Lock)
- **Milestone:** LLM chat running entirely on visitor's GPU

#### Phase 4: Networking & Collaboration
- Network.P2P (WebRTC tunnels, signaling server)
- Network.Remote (lab access pattern)
- Sync (CRDT documents)
- **Milestone:** Two machines sharing files via P2P tunnel

#### Phase 5: Ecosystem
- DevTools extension (REPL, inspectors)
- `datascript publish` (AOT compilation)
- `pages.datascript.org` hosting
- Edge injection templates (Cloudflare, Netlify)
- PWA generation + file associations
- Typst rendering
- **Milestone:** Full ecosystem operational

#### Phase 6: Domain Libraries
- Image (microscopy, WSI viewer)
- Video (frame processing)
- Stats (qPCR, dose-response, flow cytometry gating)
- Physics (simulation engine)
- Auth + Audit (institutional SSO, logging)
- **Milestone:** Life sciences demos functional

---

## 17. Proven Technical Foundation

The following claims are backed by working browser experiments in the `datascienceecosystem` repository (19 experiments, documented in the experiment report):

### Memory

1. **A Chromium tab can retain a 6+ GiB sharded shared-memory bank.** (Experiment 3)
2. **Multiple workers access a single SharedArrayBuffer without memory scaling by worker count.** (Experiment 1)
3. **A monolithic shared Wasm linear memory tops out at 4 GiB** (65,536-page limit), so the substrate must be sharded for 10 GiB+ targets. (Experiment 14)

### Compute

4. **A long-running browser workload survives minimization/backgrounding for 10+ minutes with zero throttling** when anchored with Document PiP + Wake Lock. (Experiment 4)
5. **Rust/Wasm reads data zero-copy from shared WebAssembly.Memory shards.** (Experiment 7)
6. **Rust/Wasm computes correct typed aggregates directly from the shard bank.** (Experiment 8)

### Data Pipeline

7. **DuckDB-Wasm scans multi-gigabyte Parquet files, routes typed columns into the shard bank, and processes them in distributed workers.** (Experiments 5, 6)
8. **Polars is feasible in browser Wasm at large row counts** (100M rows). (Experiments 10, 11, 12)
9. **Polars performs ~36% better with ownership-transfer arenas** vs. standard ingest. (Experiment 13)
10. **The chunked shim is ~1.7× slower than arenas but remains viable** under equal worker parallelism. (Experiment 16)
11. **The full pipeline (Parquet → DuckDB → bank → live/Polars workers) works end-to-end** with exact mutation tracking. (Experiment 18)

### GPU

12. **A single browser tab allocates and retains 23 GiB of verified compute-usable VRAM** on a 24 GiB RTX 3090 via WebGPU. (Experiment 19)
13. **`maxBufferSize` is 4 GiB per buffer; `maxStorageBufferBindingSize` is 4 GiB per binding.** (Experiment 19)
14. **The browser does not impose a VRAM ceiling above the hardware/driver limit.** (Experiment 19)

### Not Yet Proven

- Rust Arrow IPC parsing from the shard bank (failed/too slow — Experiment 9)
- Single-arena Polars at 1B rows (memory limit — Experiment 13)

---

## 18. Demo Applications

Sixteen demo applications illustrate what developers can build with DataScript. They are located in the `demos/` folder.

### Consumer / General Purpose

| # | Demo | File(s) | Key Features |
|---|---|---|---|
| 01 | Private Voice Journal | `01-private-voice-journal.ds` | WebGPU Whisper, OS folder, OPFS |
| 02 | 6 GiB Parquet Explorer | `02-parquet-explorer.ds` | DuckDB, Shard Bank, Polars, virtual scroll |
| 03 | P2P Photo Share | `03-p2p-photo-share.ds` | WebRTC tunnel, File System Access |
| 04 | $0 AI Blog | `04-zero-cost-ai-blog/` | .ds + .md authoring, WebGPU TTS, static hosting |
| 05 | Browser Jupyter | `05-browser-jupyter.ds` | JIT cells, Polars, Plot, autosave |
| 06 | Multiplayer Whiteboard | `06-multiplayer-whiteboard.ds` | WebRTC P2P, CRDT sync, infinite canvas |
| 07 | Password Manager | `07-local-password-manager.ds` | Web Crypto, P2P sync, PWA |
| 08 | GPU Spreadsheet | `08-gpu-spreadsheet.ds` | 100M rows, JIT formulas, WebGPU dispatch |
| 09 | Interactive Textbook | `09-interactive-textbook/` | .typst + .ds, WebGPU physics, offline |
| 10 | Self-Hosted LLM Chat | `10-self-hosted-llm.ds` | 7B LLM on visitor GPU, OPFS model cache |

### Life Sciences / Bioinformatics

| # | Demo | File(s) | Key Features |
|---|---|---|---|
| 11 | Cell Segmentation | `11-cell-segmentation.ds` | WebGPU U-Net, microscopy, Polars measurements |
| 12 | Pose Estimation | `12-animal-pose-estimation.ds` | WebGPU DLC, video processing, ethogram |
| 13 | Genomics Variants | `13-genomics-variant-explorer.ds` | VCF parsing, ClinVar, HIPAA-safe |
| 14 | Histopathology Viewer | `14-histopathology-viewer.ds` | WSI tile streaming, WebGPU AI, annotations |
| 15 | Lab Instruments | `15-lab-instrument-dashboard.ds` | Flow cytometry, qPCR, plate assays |
| 16 | Lab Remote Access | `16-lab-remote-access.ds` | Anti-throttle, P2P remote, audit trail |

### Graduated Resources

| # | Demo | File(s) | Key Features |
|---|---|---|---|
| 17 | Graduated Compute | `17-graduated-compute.ds` | GPU/RAM/storage overflow, cost transparency, consent, degradation |

### What the Demos Prove

Every demo works with:
- **Zero installation** for the end user (just a URL)
- **$0 compute cost** for the developer when user hardware suffices
- **Graceful cloud overflow** when local resources are insufficient — with full user consent, cost transparency, and data locality auditing
- **Data stays local by default** (HIPAA/GDPR compatible for life sciences)
- **Static hosting only** as the baseline (no backend required — cloud compute is an optional upgrade)

---

## Appendix A: Glossary

| Term | Definition |
|---|---|
| **AOT** | Ahead-of-Time compilation — compile before deployment |
| **Command Queue** | Buffer of DOM mutations in Wasm memory, flushed in batch to JS |
| **COOP/COEP** | Cross-Origin security headers required for SharedArrayBuffer |
| **CRDT** | Conflict-free Replicated Data Type — merge-friendly data structures |
| **Graduated Resources** | System that transparently routes workloads between local and cloud based on hardware probing |
| **Handle Table** | JS-side array mapping integer IDs to DOM objects |
| **JIT** | Just-in-Time compilation — compile on first execution |
| **Manifest** | Lightweight metadata describing where data lives in the Shard Bank |
| **OPFS** | Origin Private File System — browser-sandboxed high-speed storage |
| **PWA** | Progressive Web App — installable web app with native-like permissions |
| **Shard Bank** | Array of SharedArrayBuffer segments bypassing Wasm 4 GiB limit |
| **Signaling Server** | Thin WebSocket relay for WebRTC handshakes (sees zero data) |
| **WasmGC** | WebAssembly Garbage Collection — delegates GC to the browser |
| **WSI** | Whole Slide Image — gigapixel pyramidal microscopy images |

## Appendix B: Browser Compatibility Matrix

| Feature | Chrome | Firefox | Safari | Required For |
|---|---|---|---|---|
| WebAssembly | ✅ | ✅ | ✅ | Everything |
| WasmGC | ✅ 119+ | ✅ 120+ | ✅ 18.2+ | Engine GC |
| SharedArrayBuffer | ✅ (COOP/COEP) | ✅ (COOP/COEP) | ✅ (COOP/COEP) | Shard Bank |
| OPFS | ✅ | ✅ | ✅ 17+ | Vault (:local) |
| File System Access | ✅ | ❌ | ❌ | Vault (:os_folder) |
| WebGPU | ✅ 113+ | 🔜 Nightly | ❌ | GPU compute, AI |
| Web Workers | ✅ | ✅ | ✅ | Distributed compute |
| WebRTC DataChannel | ✅ | ✅ | ✅ | P2P tunnels |
| PWA Install | ✅ | ❌ | ✅ (limited) | Zero-click permissions |
| File Handlers | ✅ | ❌ | ❌ | Double-click .ds files |
| `beforeinstallprompt` | ✅ | ❌ | ❌ | Custom install button |
| Wake Lock | ✅ | ❌ | ❌ | Anti-throttling |
| Doc PiP | ✅ | ❌ | ❌ | Anti-throttling |

**Primary target:** Chromium-based browsers (Chrome, Edge, Brave, Arc).
**Secondary target:** Firefox (graceful degradation for features missing WebGPU, File System Access).
**Tertiary target:** Safari (graceful degradation).

---

*This specification describes the design intent for DataScript v1. Implementation details may evolve as browser APIs and the WebAssembly specification continue to develop.*
