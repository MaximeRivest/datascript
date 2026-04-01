# DataScript

A Julia-flavored programming language that runs entirely in the browser via WebAssembly — designed to replace the HTML/CSS/JS stack for local-first, compute-at-the-edge applications.

## Core Thesis

> The browser is the universal runtime. The visitor's hardware is the compute. The developer just serves text files.

DataScript inverts the economics of web applications: compute happens on the visitor's CPU/GPU (via Wasm + WebGPU), data stays local (OPFS + File System Access), and developers pay only for static hosting.

## Specs

- **[SPEC.md](SPEC.md)** — Core platform specification: engine architecture, standard library, storage, compute substrate, networking, UI/DOM, deployment, security, performance budgets
- **[DATA-SCIENCE-SPEC.md](DATA-SCIENCE-SPEC.md)** — Data science layer: common runtime IR, statistics, plotting (grammar of graphics), ML, deep learning, AI programming (DSPy-style), hybrid compute graphs

## Demos

17 demo applications in `demos/` showing what developers can build:

### Consumer / General Purpose
| # | Demo | Description |
|---|---|---|
| 01 | Private Voice Journal | WebGPU Whisper transcription, OS folder storage |
| 02 | Parquet Explorer | 6 GiB Parquet files, SQL, Shard Bank, Polars |
| 03 | P2P Photo Share | WebRTC tunnel, device-to-device, no cloud |
| 04 | $0 AI Blog | .ds + .md authoring, WebGPU TTS on reader's GPU |
| 05 | Browser Jupyter | JIT cells, Polars, interactive plots |
| 06 | Multiplayer Whiteboard | CRDT sync, WebRTC P2P, infinite canvas |
| 07 | Password Manager | Web Crypto, P2P sync, local encryption |
| 08 | GPU Spreadsheet | 100M rows, JIT formulas, WebGPU dispatch |
| 09 | Interactive Textbook | .typst + .ds, WebGPU physics simulations |
| 10 | Self-Hosted LLM | 7B model on visitor's GPU, $0 compute |

### Life Sciences
| # | Demo | Description |
|---|---|---|
| 11 | Cell Segmentation | Zero-install Cellpose alternative on lab GPU |
| 12 | Pose Estimation | DeepLabCut-style tracking in the browser |
| 13 | Genomics Variants | HIPAA-safe VCF analysis, ClinVar annotation |
| 14 | Histopathology | Gigapixel WSI viewer + AI tumor detection |
| 15 | Lab Instruments | Flow cytometry, qPCR, plate assays |
| 16 | Lab Remote Access | Anti-throttled workstation + P2P remote view |

### Graduated Resources
| # | Demo | Description |
|---|---|---|
| 17 | Graduated Compute | GPU/RAM/storage overflow to cloud when needed |

## Architecture

```
Users write:     .ds files (logic)  +  .md/.typst (content)
                        |
Engine:          ~1.5 MB Wasm (Rust compiler, Julia-flavored syntax)
                        |
Backends:        DuckDB | Polars | Rust Kernels | WebGPU | ONNX | LLM APIs
                        |
Storage:         OPFS (zero-click) | OS Folders (1-click) | Auto-sync
                        |
Networking:      WebRTC P2P tunnels (thin signaling server)
                        |
Distribution:    CDN-cached engine | Static hosting | PWA
```

## Three Tiers

1. **Language Creator** — builds the engine, tooling, standard library
2. **App Developer** — writes .ds + .md files, no JS/HTML/CSS required
3. **End User** — opens a URL (zero install), optionally installs PWA for persistent permissions

## Proven Foundation

Based on 19 browser experiments proving:
- 6+ GiB shared memory banks in a single tab
- 23 GiB verified compute-usable GPU VRAM via WebGPU
- Zero-copy Rust/Wasm computation over shared memory
- End-to-end Parquet → DuckDB → Shard Bank → Polars pipeline on 38.5M rows
- Anti-throttled background execution (10 min, zero missed heartbeats)

## Status

Design phase. The specs and demos describe the target API and architecture. Implementation has not started.

## License

TBD
