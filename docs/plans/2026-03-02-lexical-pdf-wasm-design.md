# Lexical-to-PDF: Architecture & Build Design

## Summary

A Rust WASM module that converts Lexical editor JSON to PDF, published as a standalone npm package (`lexical-pdf-wasm`) with TypeScript types, auto-init, and a dedicated worker entry point.

## Build Pipeline

```
cargo build --target wasm32-unknown-unknown --release
    → wasm-bindgen CLI (generates JS glue + .d.ts)
    → wasm-opt (binaryen, size optimization)
    → rolldown + rolldown-plugin-wasm (bundles TS wrapper + WASM into npm package)
```

No wasm-pack. Direct Rust toolchain + rolldown for full control.

## Project Structure

```
lexical-pdf-wasm/
├── crates/
│   └── lexical-pdf-wasm/
│       ├── Cargo.toml
│       ├── src/
│       │   ├── lib.rs              # Public API: generate_pdf(), PdfConfig, etc.
│       │   ├── wasm.rs             # #[wasm_bindgen] exports
│       │   ├── cli.rs              # CLI binary entry point
│       │   ├── lexical/
│       │   │   ├── mod.rs
│       │   │   ├── types.rs        # Lexical SerializedEditorState serde types
│       │   │   └── walker.rs       # Walk node tree → layout elements
│       │   ├── layout/
│       │   │   ├── mod.rs
│       │   │   ├── elements.rs     # Block, Inline, Image, Table, etc.
│       │   │   ├── text.rs         # Text shaping, wrapping, measurement
│       │   │   └── pagination.rs   # Page breaks, orphan/widow control
│       │   ├── pdf/
│       │   │   ├── mod.rs
│       │   │   ├── objects.rs      # PDF object model
│       │   │   ├── stream.rs       # Content stream builder
│       │   │   ├── fonts.rs        # Built-in font metrics
│       │   │   ├── images.rs       # JPEG/PNG embedding
│       │   │   └── encoding.rs     # Zlib, WinAnsi/Unicode encoding
│       │   └── config.rs           # PdfConfig types
│       └── tests/
│           ├── fixtures/           # Sample Lexical JSON
│           ├── snapshots/          # Expected PDF outputs
│           └── integration.rs
├── packages/
│   └── lexical-pdf-wasm/
│       ├── package.json
│       ├── tsdown.config.ts
│       ├── src/
│       │   ├── index.ts            # Main entry: auto-init, generatePdf(), init()
│       │   ├── types.ts            # TypeScript types for PdfConfig, etc.
│       │   ├── worker.ts           # Worker entry point (self-contained)
│       │   └── worker-api.ts       # Main-thread helper for worker communication
│       └── wasm/                   # Build output (gitignored)
├── scripts/
│   └── build-wasm.sh              # Rust → WASM pipeline
├── Cargo.toml                      # Workspace root
└── package.json                    # npm workspace root
```

## NPM Package API

```typescript
// Auto-init on first call, or explicit pre-load
export async function init(): Promise<void>;

// Core function
export async function generatePdf(
  doc: SerializedEditorState,
  config?: Partial<PdfConfig>,
  images?: Record<string, Uint8Array>,
): Promise<Uint8Array>;

// Get defaults for partial override
export function defaultConfig(): PdfConfig;

// Worker-backed generation (off main thread)
export function createPdfWorker(): PdfWorker;

interface PdfWorker {
  generatePdf(
    doc: SerializedEditorState,
    config?: Partial<PdfConfig>,
    images?: Record<string, Uint8Array>,
  ): Promise<Uint8Array>;
  terminate(): void;
}
```

### Init Strategy

- `generatePdf()` auto-initializes on first call (lazy)
- `init()` exposed for consumers who want to pre-load during app startup
- Worker initializes WASM once on creation, not per-call

### Worker Design

- `worker.ts` is a self-contained entry point bundled by rolldown
- Loads WASM, listens for messages with `{id, type, payload}`
- `createPdfWorker()` on main thread wraps `new Worker()` + promise-based request/response
- Transferable `Uint8Array` results for zero-copy transfer back to main thread

## Milestones

### M0: Project Scaffolding & Build Pipeline
- Cargo workspace with `lexical-pdf-wasm` crate (lib + wasm feature)
- npm workspace with `lexical-pdf-wasm` package
- Build script: cargo → wasm-bindgen → wasm-opt → rolldown
- Minimal "hello world" WASM function (e.g., returns a version string)
- Validate full roundtrip: Rust → WASM → JS → result in browser
- Worker entry point with hello-world validation

### M1: Core Text Rendering
- Lexical JSON parser (`lexical/types.rs`) and tree walker (`lexical/walker.rs`)
- Paragraph, heading, blockquote rendering
- All inline formatting (bold, italic, underline, strikethrough, code, highlight, sub, sup)
- Link nodes with PDF annotations
- Line break handling
- Basic layout engine: text measurement, wrapping, pagination
- PDF writer: object model, content streams, standard fonts
- Page breaks with orphan/widow control
- CLI build working (`--features cli`)
- Integration tests with fixture Lexical JSON documents

### M2: Rich Content
- List rendering (bullet, numbered, checklist) with nesting
- Table rendering with headers, col/row spans, striping
- Code block rendering with background and language label
- Horizontal rule
- Image embedding (JPEG + PNG) via ImageStore
- Image with caption

### M3: Polish
- Header/footer with page numbers and template variables ({page}, {pages}, {title}, {date})
- Document metadata (title, author, creation date)
- Default config producing good-looking output
- Callout custom node rendering
- Unknown node placeholder behavior
- Missing image behavior options (error, placeholder, skip)
- Paragraph alignment (left, center, right, justify)
- Indent support

### M4: Integration & Publishing
- npm package published with TypeScript types
- Worker entry point tested in browser
- `collectImages()` helper for fetching image URLs
- README with usage examples for main thread and worker contexts
- Package size validation (< 200 KB gzipped)

## Key Decisions

- **No wasm-pack**: Direct `cargo build` + `wasm-bindgen` CLI for control
- **Rolldown for bundling**: Modern, fast, Rollup-compatible with WASM plugin support
- **PDF 1.4**: Maximum compatibility across viewers
- **Standard fonts only (Phase 1)**: No font embedding, no font files in WASM binary
- **WinAnsi encoding**: Covers Latin-1; unsupported chars replaced with `?`
- **No regex crate**: Hand-written parsing to keep WASM binary small
- **Images provided by caller**: Module never fetches URLs
