# Lexical-to-PDF Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a Rust WASM module that converts Lexical editor JSON to PDF, published as a standalone npm package with TypeScript types, auto-init, and a worker entry point.

**Architecture:** Rust crate (`crates/lexical-pdf-wasm`) compiles to WASM via `cargo build` + `wasm-bindgen` CLI + `wasm-opt`. A TypeScript wrapper (`packages/lexical-pdf-wasm`) uses rolldown with `rolldown-plugin-wasm` to bundle the WASM and provide a clean API. The pipeline is: Lexical JSON → serde types → tree walker → layout elements → positioned boxes → PDF bytes.

**Tech Stack:** Rust (serde, serde_json, flate2, wasm-bindgen), TypeScript, rolldown, rolldown-plugin-wasm, wasm-opt (binaryen)

**Spec:** `docs/specs/lexical-pdf-wasm.md` — the authoritative reference for all types, APIs, and behavior.

---

## M0: Project Scaffolding & Build Pipeline

### Task 1: Initialize Cargo Workspace

**Files:**
- Create: `Cargo.toml` (workspace root)
- Create: `crates/lexical-pdf-wasm/Cargo.toml`
- Create: `crates/lexical-pdf-wasm/src/lib.rs`
- Create: `crates/lexical-pdf-wasm/src/wasm.rs`

**Step 1: Create workspace Cargo.toml**

```toml
# Cargo.toml (workspace root)
[workspace]
resolver = "2"
members = ["crates/lexical-pdf-wasm"]
```

**Step 2: Create crate Cargo.toml**

```toml
# crates/lexical-pdf-wasm/Cargo.toml
[package]
name = "lexical-pdf-wasm"
version = "0.1.0"
edition = "2021"

[lib]
crate-type = ["cdylib", "rlib"]

[dependencies]
serde = { version = "1", features = ["derive"] }
serde_json = "1"
flate2 = "1"

[dependencies.wasm-bindgen]
version = "0.2"
optional = true

[dependencies.serde-wasm-bindgen]
version = "0.6"
optional = true

[dependencies.console_error_panic_hook]
version = "0.1"
optional = true

[dependencies.clap]
version = "4"
features = ["derive"]
optional = true

[features]
default = []
wasm = ["wasm-bindgen", "serde-wasm-bindgen", "console_error_panic_hook"]
cli = ["clap"]

[profile.release]
lto = true
opt-level = "z"
strip = "debuginfo"
codegen-units = 1
```

**Step 3: Create minimal lib.rs**

```rust
// crates/lexical-pdf-wasm/src/lib.rs

#[cfg(feature = "wasm")]
mod wasm;

/// Returns the library version string.
pub fn version() -> &'static str {
    env!("CARGO_PKG_VERSION")
}

/// Placeholder for the main PDF generation function.
/// Takes a JSON string and returns PDF bytes.
pub fn generate_pdf_from_json(json: &str) -> Result<Vec<u8>, String> {
    // M0: Just return a minimal valid PDF to prove the pipeline works
    let _ = json;
    Ok(minimal_pdf())
}

/// Generate a minimal valid PDF document (for pipeline validation).
fn minimal_pdf() -> Vec<u8> {
    let mut buf = Vec::new();
    buf.extend_from_slice(b"%PDF-1.4\n");
    buf.extend_from_slice(b"%\xe2\xe3\xcf\xd3\n");

    let obj1_offset = buf.len();
    buf.extend_from_slice(b"1 0 obj\n<< /Type /Catalog /Pages 2 0 R >>\nendobj\n");

    let obj2_offset = buf.len();
    buf.extend_from_slice(b"2 0 obj\n<< /Type /Pages /Kids [3 0 R] /Count 1 >>\nendobj\n");

    let obj3_offset = buf.len();
    buf.extend_from_slice(
        b"3 0 obj\n<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] >>\nendobj\n",
    );

    let xref_offset = buf.len();
    buf.extend_from_slice(b"xref\n0 4\n");
    buf.extend_from_slice(format!("0000000000 65535 f \n").as_bytes());
    buf.extend_from_slice(format!("{:010} 00000 n \n", obj1_offset).as_bytes());
    buf.extend_from_slice(format!("{:010} 00000 n \n", obj2_offset).as_bytes());
    buf.extend_from_slice(format!("{:010} 00000 n \n", obj3_offset).as_bytes());

    buf.extend_from_slice(b"trailer\n<< /Size 4 /Root 1 0 R >>\n");
    buf.extend_from_slice(format!("startxref\n{}\n%%EOF\n", xref_offset).as_bytes());
    buf
}
```

**Step 4: Create minimal wasm.rs**

```rust
// crates/lexical-pdf-wasm/src/wasm.rs
use wasm_bindgen::prelude::*;

#[wasm_bindgen]
pub fn version() -> String {
    crate::version().to_string()
}

#[wasm_bindgen]
pub fn generate_pdf(json: &str) -> Result<Vec<u8>, JsValue> {
    #[cfg(feature = "wasm")]
    console_error_panic_hook::set_once();

    crate::generate_pdf_from_json(json)
        .map_err(|e| JsValue::from_str(&e))
}
```

**Step 5: Verify Rust builds**

Run: `cargo build`
Expected: Compiles successfully

Run: `cargo build --target wasm32-unknown-unknown --features wasm`
Expected: Compiles successfully (requires `rustup target add wasm32-unknown-unknown` first)

**Step 6: Commit**

```bash
git init
git add Cargo.toml crates/
git commit -m "feat: initialize Cargo workspace with lexical-pdf-wasm crate"
```

---

### Task 2: Build Script (Rust → WASM Pipeline)

**Files:**
- Create: `scripts/build-wasm.sh`

**Step 1: Create the build script**

```bash
#!/usr/bin/env bash
set -euo pipefail

CRATE_DIR="crates/lexical-pdf-wasm"
OUT_DIR="packages/lexical-pdf-wasm/wasm"
WASM_TARGET="wasm32-unknown-unknown"

echo "==> Building Rust to WASM..."
cargo build --target "$WASM_TARGET" --release --features wasm \
    --manifest-path "$CRATE_DIR/Cargo.toml"

WASM_FILE="target/$WASM_TARGET/release/lexical_pdf.wasm"

echo "==> Running wasm-bindgen..."
mkdir -p "$OUT_DIR"
wasm-bindgen "$WASM_FILE" \
    --out-dir "$OUT_DIR" \
    --target web \
    --typescript

echo "==> Optimizing with wasm-opt..."
WASM_BG="$OUT_DIR/lexical_pdf_bg.wasm"
if command -v wasm-opt &>/dev/null; then
    wasm-opt -Oz "$WASM_BG" -o "$WASM_BG"
    echo "    wasm-opt done"
else
    echo "    wasm-opt not found, skipping (install binaryen for smaller output)"
fi

echo "==> WASM build complete"
ls -lh "$OUT_DIR"
```

**Step 2: Make executable and run**

Run: `chmod +x scripts/build-wasm.sh && ./scripts/build-wasm.sh`
Expected: `packages/lexical-pdf-wasm/wasm/` contains `lexical_pdf.js`, `lexical_pdf.d.ts`, `lexical_pdf_bg.wasm`, `lexical_pdf_bg.wasm.d.ts`

**Step 3: Commit**

```bash
git add scripts/
git commit -m "feat: add WASM build script (cargo → wasm-bindgen → wasm-opt)"
```

---

### Task 3: NPM Package Scaffolding

**Files:**
- Create: `package.json` (workspace root)
- Create: `packages/lexical-pdf-wasm/package.json`
- Create: `packages/lexical-pdf-wasm/tsconfig.json`
- Create: `packages/lexical-pdf-wasm/tsdown.config.ts`
- Create: `packages/lexical-pdf-wasm/.gitignore`

**Step 1: Create root package.json**

```json
{
  "private": true,
  "workspaces": ["packages/*"]
}
```

**Step 2: Create npm package**

```json
{
  "name": "lexical-pdf-wasm",
  "version": "0.1.0",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.mjs",
      "types": "./dist/index.d.ts"
    },
    "./worker": {
      "import": "./dist/worker.mjs",
      "types": "./dist/worker.d.ts"
    }
  },
  "files": ["dist"],
  "scripts": {
    "build:wasm": "../../scripts/build-wasm.sh",
    "build:js": "tsdown",
    "build": "npm run build:wasm && npm run build:js"
  },
  "devDependencies": {
    "rolldown-plugin-wasm": "^1.0.0",
    "tsdown": "^0.6.0",
    "typescript": "^5.7.0"
  }
}
```

**Step 3: Create tsdown config**

```typescript
// packages/lexical-pdf-wasm/tsdown.config.ts
import { wasm } from 'rolldown-plugin-wasm'
import { defineConfig } from 'tsdown'

export default defineConfig({
  entry: {
    index: './src/index.ts',
    worker: './src/worker.ts',
  },
  format: 'esm',
  dts: true,
  plugins: [
    wasm({
      maxFileSize: 0, // Always emit .wasm as separate file (it's >200KB)
      targetEnv: 'browser',
    }),
  ],
})
```

**Step 4: Create tsconfig.json**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "types": ["rolldown-plugin-wasm/types"]
  },
  "include": ["src"]
}
```

**Step 5: Create .gitignore for wasm output**

```
# packages/lexical-pdf-wasm/.gitignore
wasm/
dist/
node_modules/
```

**Step 6: Install dependencies**

Run: `cd packages/lexical-pdf-wasm && npm install`
Expected: `node_modules` created with tsdown and rolldown-plugin-wasm

**Step 7: Commit**

```bash
git add package.json packages/lexical-pdf-wasm/package.json packages/lexical-pdf-wasm/tsconfig.json packages/lexical-pdf-wasm/tsdown.config.ts packages/lexical-pdf-wasm/.gitignore
git commit -m "feat: scaffold npm package with tsdown and rolldown-plugin-wasm"
```

---

### Task 4: TypeScript Wrapper (Main Entry)

**Files:**
- Create: `packages/lexical-pdf-wasm/src/index.ts`
- Create: `packages/lexical-pdf-wasm/src/types.ts`

**Step 1: Create types**

```typescript
// packages/lexical-pdf-wasm/src/types.ts

export interface PdfConfig {
  page?: Partial<PageConfig>;
  title?: string;
  author?: string;
}

export interface PageConfig {
  size?: 'A4' | 'Letter' | 'Legal';
  margins?: Partial<Margins>;
  orientation?: 'Portrait' | 'Landscape';
}

export interface Margins {
  top: number;
  right: number;
  bottom: number;
  left: number;
}

// Lexical's SerializedEditorState — we accept `unknown` since
// the Rust side does the real validation via serde.
export type SerializedEditorState = unknown;
```

Note: Start minimal. More config types will be added as M1-M3 implement features. The Rust side validates the full shape via serde; the TS types are for DX guidance only.

**Step 2: Create main entry**

```typescript
// packages/lexical-pdf-wasm/src/index.ts
import type { PdfConfig, SerializedEditorState } from './types.js';

// These will be populated by the WASM glue after init
let wasmModule: typeof import('../wasm/lexical_pdf.js') | null = null;
let initPromise: Promise<void> | null = null;

async function ensureInit(): Promise<void> {
  if (wasmModule) return;
  if (initPromise) return initPromise;

  initPromise = (async () => {
    const mod = await import('../wasm/lexical_pdf.js');
    await mod.default();
    wasmModule = mod;
  })();

  return initPromise;
}

/**
 * Pre-load the WASM module. Optional — called automatically on first use.
 */
export async function init(): Promise<void> {
  await ensureInit();
}

/**
 * Generate PDF bytes from a Lexical EditorState JSON object.
 */
export async function generatePdf(
  doc: SerializedEditorState,
  config?: Partial<PdfConfig>,
  images?: Record<string, Uint8Array>,
): Promise<Uint8Array> {
  await ensureInit();
  const json = JSON.stringify({ doc, config, images });
  const bytes = wasmModule!.generate_pdf(json);
  return new Uint8Array(bytes);
}

/**
 * Get the library version.
 */
export async function version(): Promise<string> {
  await ensureInit();
  return wasmModule!.version();
}

export type { PdfConfig, PageConfig, Margins, SerializedEditorState } from './types.js';
```

**Step 3: Build the full pipeline**

Run: `cd packages/lexical-pdf-wasm && npm run build`
Expected: `dist/` contains `index.mjs`, `index.d.ts`, and the `.wasm` file

**Step 4: Commit**

```bash
git add packages/lexical-pdf-wasm/src/
git commit -m "feat: add TypeScript wrapper with auto-init and generatePdf API"
```

---

### Task 5: Worker Entry Point

**Files:**
- Create: `packages/lexical-pdf-wasm/src/worker.ts`
- Create: `packages/lexical-pdf-wasm/src/worker-api.ts`
- Modify: `packages/lexical-pdf-wasm/src/index.ts` (add createPdfWorker export)

**Step 1: Create worker entry**

```typescript
// packages/lexical-pdf-wasm/src/worker.ts

// Self-contained worker: loads WASM and handles messages.
import wasmInit, { generate_pdf, version } from '../wasm/lexical_pdf.js';

let ready: Promise<void> | null = null;

function ensureInit(): Promise<void> {
  if (!ready) {
    ready = wasmInit();
  }
  return ready;
}

interface WorkerRequest {
  id: number;
  type: 'generatePdf' | 'version';
  payload?: string;
}

interface WorkerResponse {
  id: number;
  result?: Uint8Array | string;
  error?: string;
}

self.onmessage = async (event: MessageEvent<WorkerRequest>) => {
  const { id, type, payload } = event.data;

  try {
    await ensureInit();

    let result: Uint8Array | string;
    switch (type) {
      case 'generatePdf':
        result = new Uint8Array(generate_pdf(payload!));
        break;
      case 'version':
        result = version();
        break;
      default:
        throw new Error(`Unknown message type: ${type}`);
    }

    const response: WorkerResponse = { id, result };
    // Transfer the buffer for zero-copy
    if (result instanceof Uint8Array) {
      self.postMessage(response, [result.buffer]);
    } else {
      self.postMessage(response);
    }
  } catch (err) {
    const response: WorkerResponse = {
      id,
      error: err instanceof Error ? err.message : String(err),
    };
    self.postMessage(response);
  }
};
```

**Step 2: Create worker API helper**

```typescript
// packages/lexical-pdf-wasm/src/worker-api.ts
import type { PdfConfig, SerializedEditorState } from './types.js';

export interface PdfWorker {
  generatePdf(
    doc: SerializedEditorState,
    config?: Partial<PdfConfig>,
    images?: Record<string, Uint8Array>,
  ): Promise<Uint8Array>;
  version(): Promise<string>;
  terminate(): void;
}

export function createPdfWorker(workerUrl?: string | URL): PdfWorker {
  const worker = new Worker(
    workerUrl ?? new URL('./worker.mjs', import.meta.url),
    { type: 'module' },
  );

  let nextId = 0;
  const pending = new Map<number, { resolve: (v: any) => void; reject: (e: Error) => void }>();

  worker.onmessage = (event) => {
    const { id, result, error } = event.data;
    const entry = pending.get(id);
    if (!entry) return;
    pending.delete(id);
    if (error) {
      entry.reject(new Error(error));
    } else {
      entry.resolve(result);
    }
  };

  function request(type: string, payload?: string): Promise<any> {
    return new Promise((resolve, reject) => {
      const id = nextId++;
      pending.set(id, { resolve, reject });
      worker.postMessage({ id, type, payload });
    });
  }

  return {
    async generatePdf(doc, config, images) {
      const json = JSON.stringify({ doc, config, images });
      return request('generatePdf', json);
    },
    async version() {
      return request('version');
    },
    terminate() {
      worker.terminate();
      for (const [, { reject }] of pending) {
        reject(new Error('Worker terminated'));
      }
      pending.clear();
    },
  };
}
```

**Step 3: Re-export createPdfWorker from index.ts**

Add to the bottom of `packages/lexical-pdf-wasm/src/index.ts`:

```typescript
export { createPdfWorker, type PdfWorker } from './worker-api.js';
```

**Step 4: Build and verify**

Run: `cd packages/lexical-pdf-wasm && npm run build`
Expected: `dist/` contains `index.mjs`, `worker.mjs`, `.wasm`, and `.d.ts` files

**Step 5: Commit**

```bash
git add packages/lexical-pdf-wasm/src/
git commit -m "feat: add worker entry point and createPdfWorker API"
```

---

### Task 6: End-to-End Validation

**Files:**
- Create: `packages/lexical-pdf-wasm/test/smoke.mjs` (a quick Node/browser smoke test)

**Step 1: Create a smoke test**

```javascript
// packages/lexical-pdf-wasm/test/smoke.mjs
// Run with: node --experimental-vm-modules packages/lexical-pdf-wasm/test/smoke.mjs
import { version, generatePdf, init } from '../dist/index.mjs';

async function main() {
  console.log('Testing init...');
  await init();
  console.log('  init() OK');

  console.log('Testing version...');
  const v = await version();
  console.log(`  version: ${v}`);

  console.log('Testing generatePdf...');
  const doc = { root: { type: 'root', version: 1, children: [], direction: 'ltr' } };
  const bytes = await generatePdf(doc);
  console.log(`  PDF bytes: ${bytes.length}`);

  // Verify it starts with %PDF
  const header = new TextDecoder().decode(bytes.slice(0, 5));
  if (header !== '%PDF-') {
    throw new Error(`Expected PDF header, got: ${header}`);
  }
  console.log('  PDF header OK');

  console.log('\nAll smoke tests passed!');
}

main().catch((err) => {
  console.error('FAIL:', err);
  process.exit(1);
});
```

**Step 2: Run the smoke test**

Run: `node packages/lexical-pdf-wasm/test/smoke.mjs`
Expected: All tests pass, PDF bytes returned with valid header

Note: This may require adjustments depending on how rolldown-plugin-wasm handles the `.wasm` file in Node.js. If it fails, try running in a browser environment instead (a simple HTML file that imports the ESM).

**Step 3: Commit**

```bash
git add packages/lexical-pdf-wasm/test/
git commit -m "test: add smoke test validating full WASM pipeline"
```

---

## M1: Core Text Rendering

### Task 7: Lexical Types (Serde Deserialization)

**Files:**
- Create: `crates/lexical-pdf-wasm/src/lexical/mod.rs`
- Create: `crates/lexical-pdf-wasm/src/lexical/types.rs`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/simple-paragraph.json`
- Create: `crates/lexical-pdf-wasm/tests/lexical_parse.rs`
- Modify: `crates/lexical-pdf-wasm/src/lib.rs` (add `mod lexical`)

**Step 1: Write failing test**

Create test fixture `crates/lexical-pdf-wasm/tests/fixtures/simple-paragraph.json`:

```json
{
  "root": {
    "type": "root",
    "version": 1,
    "children": [
      {
        "type": "paragraph",
        "version": 1,
        "children": [
          {
            "type": "text",
            "version": 1,
            "text": "Hello, world!",
            "format": 0,
            "detail": 0,
            "mode": "normal",
            "style": ""
          }
        ],
        "direction": "ltr",
        "format": "",
        "indent": 0,
        "textFormat": 0,
        "textStyle": ""
      }
    ],
    "direction": "ltr",
    "format": "",
    "indent": 0
  }
}
```

Create test `crates/lexical-pdf-wasm/tests/lexical_parse.rs`:

```rust
use lexical_pdf::lexical::types::EditorState;

#[test]
fn parse_simple_paragraph() {
    let json = include_str!("fixtures/simple-paragraph.json");
    let state: EditorState = serde_json::from_str(json).expect("Failed to parse");
    assert_eq!(state.root.node_type, "root");
    assert_eq!(state.root.children.len(), 1);
}
```

**Step 2: Run test to verify it fails**

Run: `cargo test --test lexical_parse`
Expected: FAIL — module `lexical` not found

**Step 3: Implement the types**

Copy the full type definitions from `docs/specs/lexical-pdf-wasm.md` §3.1 into `crates/lexical-pdf-wasm/src/lexical/types.rs`. This is the definitive source — use the exact types from the spec.

Create `crates/lexical-pdf-wasm/src/lexical/mod.rs`:

```rust
pub mod types;
pub mod walker;
```

Add to `crates/lexical-pdf-wasm/src/lib.rs`:

```rust
pub mod lexical;
```

**Step 4: Run test to verify it passes**

Run: `cargo test --test lexical_parse`
Expected: PASS

**Step 5: Add more parse tests**

Add fixtures and tests for: heading, quote, list (bullet + numbered + checklist), code block, table, horizontal rule, link, linebreak, and all text format combinations. Each fixture should be a minimal JSON document exercising one node type.

Key test cases for the text format bitmask:
```rust
#[test]
fn parse_text_format_bitmask() {
    // format: 3 = bold + italic
    // format: 9 = bold + underline
    // format: 0 = plain
    // Verify deserialization preserves the u32 value
}
```

**Step 6: Run all tests**

Run: `cargo test`
Expected: All pass

**Step 7: Commit**

```bash
git add crates/lexical-pdf-wasm/src/lexical/ crates/lexical-pdf-wasm/tests/ crates/lexical-pdf-wasm/src/lib.rs
git commit -m "feat: implement Lexical JSON serde types with parse tests"
```

---

### Task 8: Config Types

**Files:**
- Create: `crates/lexical-pdf-wasm/src/config.rs`
- Modify: `crates/lexical-pdf-wasm/src/lib.rs` (add `mod config`)

**Step 1: Write test**

```rust
#[test]
fn default_config_is_valid() {
    let config = PdfConfig::default();
    assert_eq!(config.page.size, PageSize::A4);
    assert!(config.page.margins.top > 0.0);
}
```

**Step 2: Implement config types**

Copy the full config types from the spec §4.2 into `crates/lexical-pdf-wasm/src/config.rs`. Include the `Default` impl from §4.5. Include `Serialize` and `Deserialize` derives for all types so config can be loaded from JSON (for CLI).

**Step 3: Run tests**

Run: `cargo test`
Expected: PASS

**Step 4: Commit**

```bash
git add crates/lexical-pdf-wasm/src/config.rs crates/lexical-pdf-wasm/src/lib.rs
git commit -m "feat: implement PdfConfig types with defaults"
```

---

### Task 9: Layout Elements & Tree Walker

**Files:**
- Create: `crates/lexical-pdf-wasm/src/layout/mod.rs`
- Create: `crates/lexical-pdf-wasm/src/layout/elements.rs`
- Create: `crates/lexical-pdf-wasm/src/lexical/walker.rs`
- Create: `crates/lexical-pdf-wasm/tests/walker.rs`
- Modify: `crates/lexical-pdf-wasm/src/lib.rs` (add `mod layout`)

**Step 1: Write failing test**

```rust
// crates/lexical-pdf-wasm/tests/walker.rs
use lexical_pdf::lexical::types::EditorState;
use lexical_pdf::lexical::walker::walk;
use lexical_pdf::layout::elements::LayoutElement;

#[test]
fn walk_simple_paragraph() {
    let json = include_str!("fixtures/simple-paragraph.json");
    let state: EditorState = serde_json::from_str(json).unwrap();
    let elements = walk(&state);
    assert_eq!(elements.len(), 1);
    match &elements[0] {
        LayoutElement::Paragraph { spans, .. } => {
            assert_eq!(spans.len(), 1);
            assert_eq!(spans[0].text, "Hello, world!");
            assert!(!spans[0].bold);
        }
        other => panic!("Expected Paragraph, got {:?}", other),
    }
}
```

**Step 2: Run test to verify failure**

Run: `cargo test --test walker`
Expected: FAIL

**Step 3: Implement layout elements**

Define the `LayoutElement` enum and associated types in `crates/lexical-pdf-wasm/src/layout/elements.rs` — copy from spec §7.1 (StyledSpan, ListItem, TableRow, TableCell, LayoutElement).

**Step 4: Implement tree walker**

In `crates/lexical-pdf-wasm/src/lexical/walker.rs`:

```rust
use crate::lexical::types::*;
use crate::layout::elements::*;

pub fn walk(state: &EditorState) -> Vec<LayoutElement> {
    let mut elements = Vec::new();
    for block in &state.root.children {
        walk_block(block, &mut elements);
    }
    elements
}

fn walk_block(block: &BlockNode, out: &mut Vec<LayoutElement>) {
    match block {
        BlockNode::Paragraph(p) => {
            let spans = walk_inlines(&p.children);
            let alignment = parse_alignment(p.format.as_deref());
            out.push(LayoutElement::Paragraph {
                spans,
                alignment,
                indent: p.indent.unwrap_or(0),
            });
        }
        BlockNode::Heading(h) => {
            let spans = walk_inlines(&h.children);
            let level = parse_heading_level(&h.tag);
            let alignment = parse_alignment(h.format.as_deref());
            out.push(LayoutElement::Heading { level, spans, alignment });
        }
        BlockNode::Quote(q) => {
            let spans = walk_inlines(&q.children);
            out.push(LayoutElement::Blockquote { spans });
        }
        BlockNode::HorizontalRule(_) => {
            out.push(LayoutElement::HorizontalRule);
        }
        // List, Code, Table — implement stubs that produce empty elements for now
        _ => {}
    }
}

fn walk_inlines(nodes: &[InlineNode]) -> Vec<StyledSpan> {
    let mut spans = Vec::new();
    for node in nodes {
        match node {
            InlineNode::Text(t) => {
                spans.push(StyledSpan {
                    text: t.text.clone(),
                    bold: t.format & 1 != 0,
                    italic: t.format & 2 != 0,
                    strikethrough: t.format & 4 != 0,
                    underline: t.format & 8 != 0,
                    code: t.format & 16 != 0,
                    subscript: t.format & 32 != 0,
                    superscript: t.format & 64 != 0,
                    highlight: t.format & 128 != 0,
                    link: None,
                });
            }
            InlineNode::Link(l) | InlineNode::AutoLink(l) => {
                let inner = walk_inlines(&l.children);
                for mut span in inner {
                    span.link = Some(l.url.clone());
                    spans.push(span);
                }
            }
            InlineNode::LineBreak(_) => {
                spans.push(StyledSpan {
                    text: "\n".to_string(),
                    ..StyledSpan::default()
                });
            }
        }
    }
    spans
}

fn parse_heading_level(tag: &str) -> u8 {
    match tag {
        "h1" => 1, "h2" => 2, "h3" => 3,
        "h4" => 4, "h5" => 5, "h6" => 6,
        _ => 1,
    }
}

fn parse_alignment(format: Option<&str>) -> HorizontalAlign {
    match format {
        Some("center") => HorizontalAlign::Center,
        Some("right") => HorizontalAlign::Right,
        _ => HorizontalAlign::Left,
    }
}
```

**Step 5: Run tests**

Run: `cargo test`
Expected: PASS

**Step 6: Add more walker tests**

- Test heading h1-h6 parsing
- Test text format bitmask combinations (bold+italic, bold+underline+code, etc.)
- Test link wrapping (link children inherit the URL)
- Test blockquote
- Test linebreak produces `\n` span

**Step 7: Commit**

```bash
git add crates/lexical-pdf-wasm/src/layout/ crates/lexical-pdf-wasm/src/lexical/walker.rs crates/lexical-pdf-wasm/tests/
git commit -m "feat: implement layout elements and Lexical tree walker"
```

---

### Task 10: Font Metrics

**Files:**
- Create: `crates/lexical-pdf-wasm/src/pdf/mod.rs`
- Create: `crates/lexical-pdf-wasm/src/pdf/fonts.rs`
- Create: `crates/lexical-pdf-wasm/tests/font_metrics.rs`
- Modify: `crates/lexical-pdf-wasm/src/lib.rs` (add `mod pdf`)

**Step 1: Write failing test**

```rust
#[test]
fn helvetica_space_width() {
    let w = lexical_pdf::pdf::fonts::char_width(FontFamily::SansSerif, false, false, b' ');
    assert_eq!(w, 278); // Helvetica space = 278 units per 1000
}

#[test]
fn text_width_hello() {
    let w = lexical_pdf::pdf::fonts::text_width("Hello", FontFamily::SansSerif, false, false);
    assert!(w > 0);
}
```

**Step 2: Implement font metrics**

In `crates/lexical-pdf-wasm/src/pdf/fonts.rs`, define static arrays of character widths (256 entries each) for all 12 font variants (3 families × 4 styles). Source the width values from the Adobe AFM data (available at [Hopding/standard-fonts](https://github.com/Hopding/standard-fonts) or the PDF spec appendix).

```rust
use crate::config::FontFamily;

/// Character width in 1/1000 of a font unit.
pub fn char_width(family: FontFamily, bold: bool, italic: bool, byte: u8) -> u16 {
    let table = match (family, bold, italic) {
        (FontFamily::SansSerif, false, false) => &HELVETICA,
        (FontFamily::SansSerif, true, false) => &HELVETICA_BOLD,
        (FontFamily::SansSerif, false, true) => &HELVETICA_OBLIQUE,
        (FontFamily::SansSerif, true, true) => &HELVETICA_BOLD_OBLIQUE,
        (FontFamily::Serif, false, false) => &TIMES_ROMAN,
        // ... all 12 combinations
        _ => &HELVETICA,
    };
    table[byte as usize]
}

/// Total width of a string in font units (1/1000).
pub fn text_width(text: &str, family: FontFamily, bold: bool, italic: bool) -> u32 {
    text.as_bytes().iter().map(|&b| char_width(family, bold, italic, b) as u32).sum()
}

/// Width in points at a given font size.
pub fn text_width_pt(text: &str, family: FontFamily, bold: bool, italic: bool, size: f32) -> f32 {
    text_width(text, family, bold, italic) as f32 * size / 1000.0
}

/// PDF font name string.
pub fn pdf_font_name(family: FontFamily, bold: bool, italic: bool) -> &'static str {
    match (family, bold, italic) {
        (FontFamily::Serif, false, false) => "Times-Roman",
        (FontFamily::Serif, true, false) => "Times-Bold",
        (FontFamily::Serif, false, true) => "Times-Italic",
        (FontFamily::Serif, true, true) => "Times-BoldItalic",
        (FontFamily::SansSerif, false, false) => "Helvetica",
        (FontFamily::SansSerif, true, false) => "Helvetica-Bold",
        (FontFamily::SansSerif, false, true) => "Helvetica-Oblique",
        (FontFamily::SansSerif, true, true) => "Helvetica-BoldOblique",
        (FontFamily::Monospace, false, false) => "Courier",
        (FontFamily::Monospace, true, false) => "Courier-Bold",
        (FontFamily::Monospace, false, true) => "Courier-Oblique",
        (FontFamily::Monospace, true, true) => "Courier-BoldOblique",
    }
}

// Static width tables — 256 entries each, WinAnsi encoding.
// Values sourced from Adobe AFM files.
static HELVETICA: [u16; 256] = [
    // Generate from AFM data — each index is the WinAnsi character code,
    // value is width in 1/1000 units.
    // Index 32 (space) = 278, Index 65 (A) = 722, etc.
    // Full table needed — ~256 values.
    // ... (populate from AFM source)
];

// ... HELVETICA_BOLD, HELVETICA_OBLIQUE, HELVETICA_BOLD_OBLIQUE,
//     TIMES_ROMAN, TIMES_BOLD, TIMES_ITALIC, TIMES_BOLD_ITALIC,
//     COURIER, COURIER_BOLD, COURIER_OBLIQUE, COURIER_BOLD_OBLIQUE
```

Note: The font metric tables are large but compile-time constant. Source them from Adobe's AFM files. The `Hopding/standard-fonts` npm package has them pre-parsed as JSON — convert to Rust arrays.

**Step 3: Run tests**

Run: `cargo test --test font_metrics`
Expected: PASS

**Step 4: Commit**

```bash
git add crates/lexical-pdf-wasm/src/pdf/
git commit -m "feat: add font metrics for 14 standard PDF fonts"
```

---

### Task 11: PDF Object Model & Writer

**Files:**
- Create: `crates/lexical-pdf-wasm/src/pdf/objects.rs`
- Create: `crates/lexical-pdf-wasm/src/pdf/stream.rs`
- Create: `crates/lexical-pdf-wasm/src/pdf/encoding.rs`
- Create: `crates/lexical-pdf-wasm/tests/pdf_writer.rs`

**Step 1: Write failing test**

```rust
#[test]
fn write_minimal_pdf() {
    let mut doc = PdfDocument::new();
    doc.add_page(595.28, 841.89); // A4
    let bytes = doc.finish();
    let header = std::str::from_utf8(&bytes[..5]).unwrap();
    assert_eq!(header, "%PDF-");
    // Verify it contains xref and trailer
    let text = String::from_utf8_lossy(&bytes);
    assert!(text.contains("xref"));
    assert!(text.contains("%%EOF"));
}
```

**Step 2: Implement PDF object model**

`crates/lexical-pdf-wasm/src/pdf/objects.rs`:

```rust
/// A PDF document builder. Tracks objects, assigns IDs, writes the final byte stream.
pub struct PdfDocument {
    objects: Vec<PdfObject>,
    pages: Vec<u32>,         // Object IDs of page objects
    catalog_id: u32,
    pages_id: u32,
}

struct PdfObject {
    id: u32,
    data: Vec<u8>,           // Serialized PDF object bytes
}

impl PdfDocument {
    pub fn new() -> Self { ... }

    /// Allocate the next object ID.
    pub fn alloc_id(&mut self) -> u32 { ... }

    /// Add a raw object.
    pub fn add_object(&mut self, id: u32, data: Vec<u8>) { ... }

    /// Add a page with given dimensions (in points).
    pub fn add_page(&mut self, width: f32, height: f32) -> u32 { ... }

    /// Add a content stream to a page. Compresses with FlateDecode.
    pub fn set_page_contents(&mut self, page_id: u32, content: &[u8]) { ... }

    /// Add a font resource. Returns the font reference name (e.g., "F1").
    pub fn add_font(&mut self, name: &str) -> String { ... }

    /// Finalize: write all objects, xref, trailer. Returns PDF bytes.
    pub fn finish(self) -> Vec<u8> { ... }
}
```

The `finish()` method:
1. Writes `%PDF-1.4` header + binary comment
2. Writes each object with `N 0 obj ... endobj`, recording byte offsets
3. Updates the pages dictionary with the actual page list
4. Writes the xref table with recorded offsets
5. Writes the trailer with `/Root` and `/Size`
6. Writes `startxref` and `%%EOF`

**Step 3: Implement content stream builder**

`crates/lexical-pdf-wasm/src/pdf/stream.rs`:

```rust
/// Builds PDF content stream operators.
pub struct ContentStream {
    buf: Vec<u8>,
}

impl ContentStream {
    pub fn new() -> Self { Self { buf: Vec::new() } }

    /// Begin text object
    pub fn begin_text(&mut self) { self.buf.extend_from_slice(b"BT\n"); }

    /// End text object
    pub fn end_text(&mut self) { self.buf.extend_from_slice(b"ET\n"); }

    /// Set font: /F1 12 Tf
    pub fn set_font(&mut self, name: &str, size: f32) {
        write!(self.buf, "/{} {} Tf\n", name, size).unwrap();
    }

    /// Move text position: x y Td
    pub fn move_to(&mut self, x: f32, y: f32) {
        write!(self.buf, "{} {} Td\n", x, y).unwrap();
    }

    /// Show text: (escaped string) Tj
    pub fn show_text(&mut self, text: &str) {
        self.buf.push(b'(');
        for &b in text.as_bytes() {
            match b {
                b'(' | b')' | b'\\' => { self.buf.push(b'\\'); self.buf.push(b); }
                _ => self.buf.push(b),
            }
        }
        self.buf.extend_from_slice(b") Tj\n");
    }

    /// Draw a rectangle
    pub fn rect(&mut self, x: f32, y: f32, w: f32, h: f32) { ... }

    /// Set fill color (RGB)
    pub fn set_fill_color(&mut self, r: f32, g: f32, b: f32) { ... }

    /// Set stroke color (RGB)
    pub fn set_stroke_color(&mut self, r: f32, g: f32, b: f32) { ... }

    /// Draw a line
    pub fn line(&mut self, x1: f32, y1: f32, x2: f32, y2: f32) { ... }

    /// Get the raw bytes
    pub fn finish(self) -> Vec<u8> { self.buf }
}
```

**Step 4: Implement encoding**

`crates/lexical-pdf-wasm/src/pdf/encoding.rs`:

```rust
use flate2::write::ZlibEncoder;
use flate2::Compression;
use std::io::Write;

/// Compress bytes with zlib (FlateDecode).
pub fn compress(data: &[u8]) -> Vec<u8> {
    let mut encoder = ZlibEncoder::new(Vec::new(), Compression::default());
    encoder.write_all(data).unwrap();
    encoder.finish().unwrap()
}

/// Encode a Rust string to WinAnsi bytes. Characters outside WinAnsi are replaced with '?'.
pub fn to_win_ansi(s: &str) -> Vec<u8> {
    s.chars().map(|c| {
        let cp = c as u32;
        if cp < 128 {
            cp as u8
        } else {
            // Map common Unicode to WinAnsi code points
            match cp {
                0x2018 => 0x91, // left single quote
                0x2019 => 0x92, // right single quote
                0x201C => 0x93, // left double quote
                0x201D => 0x94, // right double quote
                0x2013 => 0x96, // en dash
                0x2014 => 0x97, // em dash
                0x2026 => 0x85, // ellipsis
                0x2022 => 0x95, // bullet
                // Latin-1 supplement (U+00A0–U+00FF) maps directly
                0x00A0..=0x00FF => cp as u8,
                _ => b'?',
            }
        }
    }).collect()
}
```

**Step 5: Run tests**

Run: `cargo test`
Expected: PASS — minimal PDF is valid

**Step 6: Commit**

```bash
git add crates/lexical-pdf-wasm/src/pdf/ crates/lexical-pdf-wasm/tests/pdf_writer.rs
git commit -m "feat: implement PDF object model, content streams, and encoding"
```

---

### Task 12: Text Layout (Wrapping & Measurement)

**Files:**
- Create: `crates/lexical-pdf-wasm/src/layout/text.rs`
- Create: `crates/lexical-pdf-wasm/tests/text_layout.rs`

**Step 1: Write failing test**

```rust
#[test]
fn wrap_short_text_no_break() {
    let spans = vec![StyledSpan { text: "Hello".into(), ..Default::default() }];
    let style = TextStyle::default(); // 11pt Serif
    let lines = wrap_text(&spans, &style, 500.0); // Wide enough for "Hello"
    assert_eq!(lines.len(), 1);
}

#[test]
fn wrap_long_text_breaks() {
    let spans = vec![StyledSpan {
        text: "The quick brown fox jumps over the lazy dog and keeps going for a while".into(),
        ..Default::default()
    }];
    let style = TextStyle::default();
    let lines = wrap_text(&spans, &style, 200.0); // Narrow
    assert!(lines.len() > 1);
}
```

**Step 2: Implement text wrapping**

`crates/lexical-pdf-wasm/src/layout/text.rs`:

The text wrapper takes a slice of `StyledSpan`s and a max width, and produces `TextLine`s. Each `TextLine` contains positioned text runs.

Algorithm:
1. Walk through spans, measuring word-by-word using font metrics
2. When accumulated width exceeds max, break to new line
3. Handle explicit `\n` breaks (from linebreak nodes)
4. Return a list of `TextLine` structs with (x, text, font_state) per run

```rust
pub struct TextLine {
    pub runs: Vec<TextRun>,
    pub width: f32,
    pub height: f32,      // line_height * font_size
}

pub struct TextRun {
    pub text: String,
    pub x: f32,
    pub font_family: FontFamily,
    pub bold: bool,
    pub italic: bool,
    pub font_size: f32,
    pub color: Color,
    pub underline: bool,
    pub strikethrough: bool,
    pub link: Option<String>,
}

pub fn wrap_text(
    spans: &[StyledSpan],
    style: &TextStyle,
    max_width: f32,
) -> Vec<TextLine> { ... }
```

**Step 3: Run tests**

Run: `cargo test --test text_layout`
Expected: PASS

**Step 4: Commit**

```bash
git add crates/lexical-pdf-wasm/src/layout/text.rs crates/lexical-pdf-wasm/tests/text_layout.rs
git commit -m "feat: implement text measurement and line wrapping"
```

---

### Task 13: Pagination

**Files:**
- Create: `crates/lexical-pdf-wasm/src/layout/pagination.rs`
- Create: `crates/lexical-pdf-wasm/tests/pagination.rs`

**Step 1: Write failing test**

```rust
#[test]
fn single_paragraph_fits_one_page() {
    let elements = vec![LayoutElement::Paragraph {
        spans: vec![StyledSpan { text: "Short text".into(), ..Default::default() }],
        alignment: HorizontalAlign::Left,
        indent: 0,
    }];
    let config = PdfConfig::default();
    let pages = paginate(&elements, &config);
    assert_eq!(pages.len(), 1);
    assert!(!pages[0].boxes.is_empty());
}
```

**Step 2: Implement pagination**

The paginator takes layout elements and config, and produces `Page`s containing `PositionedBox`es.

```rust
pub fn paginate(elements: &[LayoutElement], config: &PdfConfig) -> Vec<Page> {
    // 1. Calculate content area from page size and margins
    // 2. For each element, measure its height
    // 3. If it fits on current page, add it
    // 4. If not, start a new page
    // 5. Apply orphan/widow rules for paragraphs
    // 6. Apply heading rule (never orphan at bottom)
}
```

See spec §7.2 and §7.3 for the positioning model and pagination rules.

**Step 3: Run tests, add more tests**

Test cases:
- Single element fits one page
- Many elements span multiple pages
- Heading at bottom of page moves to next page
- Paragraph split respects widow/orphan (2 lines minimum each side)

**Step 4: Commit**

```bash
git add crates/lexical-pdf-wasm/src/layout/pagination.rs crates/lexical-pdf-wasm/tests/pagination.rs
git commit -m "feat: implement pagination with orphan/widow control"
```

---

### Task 14: Render Pipeline (Elements → PDF Bytes)

**Files:**
- Modify: `crates/lexical-pdf-wasm/src/lib.rs` (implement real `generate_pdf`)
- Create: `crates/lexical-pdf-wasm/tests/integration.rs`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/heading-and-paragraph.json`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/formatted-text.json`

**Step 1: Write failing integration test**

```rust
#[test]
fn generate_pdf_simple_document() {
    let json = include_str!("fixtures/simple-paragraph.json");
    let state: EditorState = serde_json::from_str(json).unwrap();
    let config = PdfConfig::default();
    let images = ImageStore::new();
    let bytes = lexical_pdf::generate_pdf(&state, &config, &images).unwrap();
    assert!(bytes.len() > 100);
    assert_eq!(&bytes[..5], b"%PDF-");
}
```

**Step 2: Wire everything together in lib.rs**

Replace the placeholder `generate_pdf_from_json` with the real pipeline:

```rust
pub fn generate_pdf(
    doc: &EditorState,
    config: &PdfConfig,
    images: &ImageStore,
) -> Result<Vec<u8>, PdfError> {
    // 1. Walk the Lexical tree → layout elements
    let elements = lexical::walker::walk(doc);

    // 2. Paginate → pages with positioned boxes
    let pages = layout::pagination::paginate(&elements, config);

    // 3. Render pages → PDF bytes
    pdf::render(&pages, config, images)
}
```

Implement `pdf::render()` in `crates/lexical-pdf-wasm/src/pdf/mod.rs`:

```rust
pub fn render(pages: &[Page], config: &PdfConfig, images: &ImageStore) -> Result<Vec<u8>, PdfError> {
    let mut doc = PdfDocument::new();

    // Register fonts
    let fonts = register_standard_fonts(&mut doc);

    for page in pages {
        let page_id = doc.add_page(
            config.page.width(),
            config.page.height(),
        );

        let mut stream = ContentStream::new();
        for positioned_box in &page.boxes {
            render_box(&mut stream, positioned_box, &fonts, config)?;
        }

        doc.set_page_contents(page_id, &stream.finish());
    }

    Ok(doc.finish())
}
```

**Step 3: Run tests**

Run: `cargo test --test integration`
Expected: PASS

**Step 4: Add more integration tests**

- Heading + paragraph document
- Bold/italic/underline formatted text
- Multiple paragraphs spanning two pages
- Link with annotation
- Empty document (no children)

**Step 5: Commit**

```bash
git add crates/lexical-pdf-wasm/src/ crates/lexical-pdf-wasm/tests/
git commit -m "feat: wire up full render pipeline (Lexical JSON → PDF bytes)"
```

---

### Task 15: Update WASM Bindings

**Files:**
- Modify: `crates/lexical-pdf-wasm/src/wasm.rs`

**Step 1: Update wasm.rs to use the real API**

```rust
use wasm_bindgen::prelude::*;
use crate::config::PdfConfig;
use crate::lexical::types::EditorState;

#[wasm_bindgen]
pub fn version() -> String {
    crate::version().to_string()
}

#[wasm_bindgen]
pub fn generate_pdf(json: &str) -> Result<Vec<u8>, JsValue> {
    console_error_panic_hook::set_once();

    // Parse the combined JSON payload from the TS wrapper
    let payload: serde_json::Value = serde_json::from_str(json)
        .map_err(|e| JsValue::from_str(&format!("JSON parse error: {}", e)))?;

    let doc: EditorState = serde_json::from_value(
        payload.get("doc").cloned().unwrap_or(serde_json::Value::Null)
    ).map_err(|e| JsValue::from_str(&format!("Invalid document: {}", e)))?;

    let config: PdfConfig = payload.get("config")
        .and_then(|v| serde_json::from_value(v.clone()).ok())
        .unwrap_or_default();

    let images = crate::ImageStore::new(); // TODO: deserialize images in M2

    crate::generate_pdf(&doc, &config, &images)
        .map_err(|e| JsValue::from_str(&format!("{:?}", e)))
}

#[wasm_bindgen]
pub fn default_config() -> JsValue {
    let config = PdfConfig::default();
    serde_wasm_bindgen::to_value(&config).unwrap()
}
```

**Step 2: Rebuild WASM and run smoke test**

Run: `./scripts/build-wasm.sh && cd packages/lexical-pdf-wasm && npm run build`
Run: `node packages/lexical-pdf-wasm/test/smoke.mjs`
Expected: Returns a valid PDF with content

**Step 3: Commit**

```bash
git add crates/lexical-pdf-wasm/src/wasm.rs
git commit -m "feat: update WASM bindings to use real PDF generation pipeline"
```

---

## M2: Rich Content

### Task 16: List Rendering

**Files:**
- Modify: `crates/lexical-pdf-wasm/src/lexical/walker.rs` (add list walking)
- Modify: `crates/lexical-pdf-wasm/src/layout/pagination.rs` (add list layout)
- Modify: `crates/lexical-pdf-wasm/src/pdf/mod.rs` (add list rendering)
- Create: `crates/lexical-pdf-wasm/tests/fixtures/list-bullet.json`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/list-numbered.json`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/list-checklist.json`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/list-nested.json`

**Step 1: Write failing test**

```rust
#[test]
fn walk_bullet_list() {
    let json = include_str!("fixtures/list-bullet.json");
    let state: EditorState = serde_json::from_str(json).unwrap();
    let elements = walk(&state);
    match &elements[0] {
        LayoutElement::List { ordered, items } => {
            assert!(!ordered);
            assert!(items.len() >= 2);
        }
        _ => panic!("Expected List"),
    }
}
```

**Step 2: Implement list walking, layout, and rendering**

Walker: Handle `BlockNode::List` → `LayoutElement::List`. Walk `ListItemNode` children, handling both inline content and nested `BlockNode::List` for nesting.

Layout: Lists are rendered as indented paragraphs with bullet/number prefixes. Each nesting level adds `list.indent` points of left margin.

Rendering: Draw bullet char (`•`) or number (`1.`) at the indent position, then render the item text.

**Step 3: Run tests, commit**

---

### Task 17: Table Rendering

**Files:**
- Modify: walker, pagination, pdf renderer
- Create: `crates/lexical-pdf-wasm/tests/fixtures/table-simple.json`
- Create: `crates/lexical-pdf-wasm/tests/fixtures/table-with-headers.json`

**Step 1: Write failing test for table walking and rendering**

**Step 2: Implement**

Walker: Handle `BlockNode::Table` → `LayoutElement::Table`. Walk rows and cells, recursively walking block content inside cells.

Layout: Calculate column widths (from `col_widths` or equal distribution). Measure cell content height. Position cells in a grid.

Rendering: Draw cell borders, background colors (headers, stripes), and cell content. Repeat header row on continuation pages.

**Step 3: Run tests, commit**

---

### Task 18: Code Block Rendering

**Files:**
- Modify: walker, pagination, pdf renderer
- Create: `crates/lexical-pdf-wasm/tests/fixtures/code-block.json`

**Step 1: Write failing test**

**Step 2: Implement**

Walker: Handle `BlockNode::Code` → `LayoutElement::CodeBlock`. Concatenate `CodeHighlightNode` text and `LineBreakNode` as `\n`.

Layout: Monospace font, background rectangle, padding. If code block fits on one page, keep together. If too tall, split at line boundaries.

Rendering: Draw background rect, then render each line in monospace. Optionally show language label.

**Step 3: Run tests, commit**

---

### Task 19: Horizontal Rule & Image Embedding

**Files:**
- Modify: walker, pagination, pdf renderer
- Create: `crates/lexical-pdf-wasm/src/pdf/images.rs`
- Create: test fixtures

**Step 1: Horizontal rule**

Already handled in walker (Task 9). Add rendering: draw a centered line using the `HrStyle` config.

**Step 2: Image embedding**

Implement `crates/lexical-pdf-wasm/src/pdf/images.rs`:
- Detect JPEG vs PNG from magic bytes
- JPEG: embed with DCTDecode (passthrough — no re-encoding)
- PNG: extract raw RGB data, compress with FlateDecode (discard alpha)
- Add image as XObject in the PDF

Update WASM bindings to deserialize the `images` map from the JS payload into `ImageStore`.

**Step 3: Run tests, commit**

---

## M3: Polish

### Task 20: Header/Footer with Page Numbers

**Files:**
- Modify: `crates/lexical-pdf-wasm/src/pdf/mod.rs`
- Modify: `crates/lexical-pdf-wasm/src/layout/pagination.rs`

Implement template variable substitution: `{page}`, `{pages}`, `{title}`, `{date}`.
Render header/footer on each page using the config's `HeaderFooter` struct.
This is a post-processing step after pagination (we know total page count).

---

### Task 21: Document Metadata

**Files:**
- Modify: `crates/lexical-pdf-wasm/src/pdf/objects.rs`

Add `/Info` dictionary with `/Title`, `/Author`, `/CreationDate` to the PDF trailer.

---

### Task 22: Callout Node, Unknown Node Handling, Missing Image Behavior

**Files:**
- Modify: walker (add callout custom node matching via `serde_json::Value`)
- Modify: walker (implement `UnknownNodeBehavior::Skip` and `::Placeholder`)
- Modify: renderer (implement `MissingImageBehavior` variants)

---

### Task 23: Alignment & Indent Support

**Files:**
- Modify: layout/pagination (use `alignment` from LayoutElement)
- Modify: renderer (position text according to alignment)
- Modify: renderer (apply indent as left margin offset)

Support `"left"`, `"center"`, `"right"`, `"justify"` alignment. Justify requires adjusting word spacing.

---

### Task 24: Default Style Tuning

Review the default `StyleConfig` values and adjust for good typography:
- Body: 11pt Serif, 1.5 line height
- H1: 24pt bold, H2: 20pt bold, H3: 16pt bold
- Code: 10pt Monospace with light gray background
- Links: blue with underline
- Blockquote: left border, italic
- Tables: light header background, thin borders

---

## M4: Integration & Publishing

### Task 25: CLI Binary

**Files:**
- Create: `crates/lexical-pdf-wasm/src/cli.rs`
- Modify: `crates/lexical-pdf-wasm/Cargo.toml` (add `[[bin]]` section)

Implement the CLI from spec §6 using clap. Read JSON from stdin/file, write PDF to stdout/file. Resolve images from `--images-dir`.

```toml
[[bin]]
name = "lexical-pdf-wasm"
path = "src/cli.rs"
required-features = ["cli"]
```

---

### Task 26: NPM Package Polish

**Files:**
- Modify: `packages/lexical-pdf-wasm/src/types.ts` (add all config types from spec)
- Modify: `packages/lexical-pdf-wasm/package.json` (add keywords, description, repository)

Expand TypeScript types to cover the full `PdfConfig` surface. Add JSDoc comments. Verify `npm pack` produces a clean package.

---

### Task 27: Package Size Validation

Run: `./scripts/build-wasm.sh && cd packages/lexical-pdf-wasm && npm run build`
Check: `gzip -c dist/*.wasm | wc -c` should be < 200KB
If over budget: review dependencies, enable more aggressive LTO, check for unused code paths.

---

### Task 28: Final Integration Test

Create an end-to-end test that:
1. Takes a complex Lexical JSON document (headings, paragraphs, lists, tables, code, images, links)
2. Generates a PDF via the npm package API
3. Verifies the PDF is valid (opens without error)
4. Verifies page count is reasonable

Run in both main-thread and worker contexts.

---

## Dependency Installation Checklist

Before starting, ensure these are installed:

```bash
# Rust toolchain
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli

# Optional but recommended
brew install binaryen  # provides wasm-opt

# Node.js
node --version  # >= 18
npm --version   # >= 9
```
