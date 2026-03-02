# Lexical-to-PDF WASM Module Specification

## 1. Overview

A Rust library compiled to WebAssembly that converts Lexical editor JSON documents into PDF files. The module is designed to work in three contexts:

- **Browser**: Import as ES module, call from JavaScript/TypeScript
- **CLI**: Standalone binary that reads Lexical JSON from stdin/file, writes PDF to stdout/file
- **Library**: Import as a Rust crate from other Rust code (e.g., a server-side renderer)

The module accepts a Lexical `SerializedEditorState` JSON document plus optional configuration (styling, page layout, image data) and returns PDF bytes. It has no side effects — no file I/O, no network access, no DOM dependency.

## 2. Project Structure

```
crates/
└── lexical-pdf-wasm/
    ├── Cargo.toml
    ├── src/
    │   ├── lib.rs              # Public API: generate_pdf(), PdfConfig, etc.
    │   ├── wasm.rs             # #[wasm_bindgen] exports (thin wrapper over lib)
    │   ├── cli.rs              # CLI binary entry point
    │   ├── lexical/
    │   │   ├── mod.rs          # Lexical types and parser
    │   │   ├── types.rs        # Lexical SerializedEditorState serde types
    │   │   └── walker.rs       # Walk Lexical node tree, emit layout elements
    │   ├── layout/
    │   │   ├── mod.rs          # Layout engine: elements → positioned boxes
    │   │   ├── elements.rs     # Block, Inline, Image, Table, CodeBlock, etc.
    │   │   ├── text.rs         # Text shaping, wrapping, span measurement
    │   │   └── pagination.rs   # Page break logic, orphan/widow control
    │   ├── pdf/
    │   │   ├── mod.rs          # PDF writer: positioned boxes → PDF bytes
    │   │   ├── objects.rs      # PDF object model (catalog, pages, fonts, xref)
    │   │   ├── stream.rs       # Content stream builder (PostScript operators)
    │   │   ├── fonts.rs        # Built-in font metrics + embedded font support
    │   │   ├── images.rs       # JPEG/PNG embedding
    │   │   └── encoding.rs     # Zlib, ASCII85, WinAnsi/Unicode encoding
    │   └── config.rs           # PdfConfig, PageConfig, StyleConfig types
    └── tests/
        ├── fixtures/           # Sample Lexical JSON documents
        ├── snapshots/          # Expected PDF byte outputs
        └── integration.rs      # End-to-end tests
```

## 3. Lexical Input Format

The module accepts Lexical's `SerializedEditorState` as produced by `editor.getEditorState().toJSON()`. This is a tree-structured JSON format where the root node contains block-level children, and each block node contains inline children (text, links, etc.).

### 3.1 Rust Types

```rust
use serde::{Deserialize, Serialize};

/// Top-level editor state — the input to the PDF generator.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct EditorState {
    pub root: RootNode,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct RootNode {
    #[serde(rename = "type")]
    pub node_type: String,              // Always "root"
    pub version: u32,                   // Always 1
    pub children: Vec<BlockNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,         // Element-level alignment (unused on root)
    pub indent: Option<u32>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Direction {
    Ltr,
    Rtl,
}

// --- Block Nodes ---
// Block nodes are direct children of root (or of table cells, list items).

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
pub enum BlockNode {
    #[serde(rename = "paragraph")]
    Paragraph(ParagraphNode),
    #[serde(rename = "heading")]
    Heading(HeadingNode),
    #[serde(rename = "quote")]
    Quote(QuoteNode),
    #[serde(rename = "list")]
    List(ListNode),
    #[serde(rename = "code")]
    Code(CodeNode),
    #[serde(rename = "table")]
    Table(TableNode),
    #[serde(rename = "horizontalrule")]
    HorizontalRule(HorizontalRuleNode),
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ParagraphNode {
    pub version: u32,
    pub children: Vec<InlineNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,         // "left", "center", "right", "justify"
    pub indent: Option<u32>,
    #[serde(rename = "textFormat")]
    pub text_format: Option<u32>,
    #[serde(rename = "textStyle")]
    pub text_style: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct HeadingNode {
    pub version: u32,
    pub tag: String,                    // "h1" through "h6"
    pub children: Vec<InlineNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct QuoteNode {
    pub version: u32,
    pub children: Vec<InlineNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ListNode {
    pub version: u32,
    #[serde(rename = "listType")]
    pub list_type: String,              // "bullet", "number", "check"
    pub tag: String,                    // "ul" or "ol"
    pub start: u32,                     // Starting number for ordered lists
    pub children: Vec<ListItemNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ListItemNode {
    #[serde(rename = "type")]
    pub node_type: String,              // Always "listitem"
    pub version: u32,
    pub value: u32,                     // Ordinal position (1, 2, 3...)
    pub checked: Option<bool>,          // Only for check lists
    pub children: Vec<InlineOrBlockNode>, // Can contain inline nodes or nested ListNode
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

/// List items can contain either inline nodes or nested block nodes (for nested lists).
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(untagged)]
pub enum InlineOrBlockNode {
    Block(BlockNode),
    Inline(InlineNode),
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CodeNode {
    pub version: u32,
    pub language: Option<String>,       // "javascript", "python", "rust", etc.
    pub children: Vec<CodeChildNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

/// Children of a CodeNode — either highlighted text tokens or line breaks.
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
pub enum CodeChildNode {
    #[serde(rename = "code-highlight")]
    CodeHighlight(CodeHighlightNode),
    #[serde(rename = "linebreak")]
    LineBreak(LineBreakNode),
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CodeHighlightNode {
    pub version: u32,
    pub text: String,
    #[serde(rename = "highlightType")]
    pub highlight_type: Option<String>, // "keyword", "string", "comment", etc.
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TableNode {
    pub version: u32,
    #[serde(rename = "colWidths")]
    pub col_widths: Option<Vec<f32>>,
    pub children: Vec<TableRowNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TableRowNode {
    #[serde(rename = "type")]
    pub node_type: String,              // Always "tablerow"
    pub version: u32,
    pub height: Option<f32>,
    pub children: Vec<TableCellNode>,
    pub direction: Option<Direction>,
    pub format: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TableCellNode {
    #[serde(rename = "type")]
    pub node_type: String,              // Always "tablecell"
    pub version: u32,
    #[serde(rename = "colSpan")]
    pub col_span: Option<u32>,
    #[serde(rename = "rowSpan")]
    pub row_span: Option<u32>,
    #[serde(rename = "headerState")]
    pub header_state: Option<u32>,      // Bitmask: 0=none, 1=row, 2=column, 3=both
    pub width: Option<f32>,
    #[serde(rename = "backgroundColor")]
    pub background_color: Option<String>,
    pub children: Vec<BlockNode>,       // Usually contains ParagraphNodes
    pub direction: Option<Direction>,
    pub format: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct HorizontalRuleNode {
    pub version: u32,
}

// --- Inline Nodes ---
// Inline nodes are children of paragraph, heading, quote, and list item nodes.

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type")]
pub enum InlineNode {
    #[serde(rename = "text")]
    Text(TextNode),
    #[serde(rename = "link")]
    Link(LinkNode),
    #[serde(rename = "autolink")]
    AutoLink(LinkNode),
    #[serde(rename = "linebreak")]
    LineBreak(LineBreakNode),
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TextNode {
    pub version: u32,
    pub text: String,
    pub format: u32,                    // Bitmask — see §3.2
    pub detail: Option<u32>,            // IS_DIRECTIONLESS=1, IS_UNMERGEABLE=2
    pub mode: Option<String>,           // "normal", "token", "segmented"
    pub style: Option<String>,          // Inline CSS string (e.g., "color: red;")
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct LinkNode {
    pub version: u32,
    pub url: String,
    pub rel: Option<String>,
    pub target: Option<String>,
    pub title: Option<String>,
    pub children: Vec<InlineNode>,      // Usually TextNodes
    pub direction: Option<Direction>,
    pub format: Option<String>,
    pub indent: Option<u32>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct LineBreakNode {
    pub version: u32,
}
```

### 3.2 Text Format Bitmask

Text formatting in Lexical is stored as a `u32` bitmask on each `TextNode`. Multiple formats can be combined.

| Bit | Value | Format |
|-----|-------|--------|
| 0 | `1` | Bold |
| 1 | `2` | Italic |
| 2 | `4` | Strikethrough |
| 3 | `8` | Underline |
| 4 | `16` | Code (inline) |
| 5 | `32` | Subscript |
| 6 | `64` | Superscript |
| 7 | `128` | Highlight |

Examples: `format: 3` = bold + italic. `format: 9` = bold + underline. `format: 0` = no formatting.

### 3.3 Supported Block Nodes

| Node Type | Tag/Subtype | PDF Rendering |
|-----------|-------------|---------------|
| `paragraph` | — | Styled paragraph block |
| `heading` | `h1`–`h6` | Styled heading block |
| `quote` | — | Blockquote with left border |
| `list` | `bullet`, `number`, `check` | Bulleted, numbered, or checklist |
| `code` | — | Monospace block with background |
| `table` | — | Grid table with optional header rows |
| `horizontalrule` | — | Horizontal rule line |

### 3.4 Supported Inline Formatting

| Format Bit | PDF Effect |
|-----------|-----------|
| Bold (`1`) | Bold font variant |
| Italic (`2`) | Italic/oblique font variant |
| Strikethrough (`4`) | Line drawn through text |
| Underline (`8`) | Line drawn beneath text |
| Code (`16`) | Monospace font, optional background highlight |
| Subscript (`32`) | Smaller font, lowered baseline |
| Superscript (`64`) | Smaller font, raised baseline |
| Highlight (`128`) | Background color behind text |

### 3.5 Inline Nodes

| Node Type | PDF Effect |
|-----------|-----------|
| `text` | Rendered text with bitmask formatting |
| `link` / `autolink` | Colored text + PDF link annotation |
| `linebreak` | Forced line break within a block |

### 3.6 Custom/Unknown Nodes

Lexical editors frequently register custom node types (e.g., `image`, `callout`, `collapsible`, `embed`). The module handles these through an extensible custom node system:

**Built-in custom node support** (recognized by type name):

| Node Type | Expected Fields | PDF Rendering |
|-----------|----------------|---------------|
| `image` | `src`, `altText?`, `caption?`, `width?`, `height?` | Embedded image with optional caption |
| `callout` | `emoji?`, `text`, `calloutType?` | Highlighted box with text |

**Unknown nodes**: Rendered as a subtle placeholder box with the node type name, or skipped entirely (configurable via `UnknownNodeBehavior`).

Custom nodes are deserialized as `serde_json::Value` and matched by their `type` field. This keeps the core types clean while allowing the walker to extract known fields from recognized custom nodes.

## 4. Public API

### 4.1 Core Function

```rust
/// Generate a PDF from a Lexical editor state document.
///
/// Returns PDF bytes on success, or a structured error.
pub fn generate_pdf(
    doc: &EditorState,
    config: &PdfConfig,
    images: &ImageStore,
) -> Result<Vec<u8>, PdfError> { ... }
```

### 4.2 Configuration

```rust
pub struct PdfConfig {
    pub page: PageConfig,
    pub style: StyleConfig,
    pub header: Option<HeaderFooter>,
    pub footer: Option<HeaderFooter>,
    pub unknown_node: UnknownNodeBehavior,
    pub title: Option<String>,
    pub author: Option<String>,
}

pub struct PageConfig {
    pub size: PageSize,                 // A4, Letter, Legal, or Custom(w, h)
    pub margins: Margins,              // top, right, bottom, left in points
    pub orientation: Orientation,      // Portrait or Landscape
}

pub enum PageSize {
    A4,                                // 595.28 × 841.89 pt
    Letter,                            // 612 × 792 pt
    Legal,                             // 612 × 1008 pt
    Custom(f32, f32),                  // width × height in points
}

pub struct Margins {
    pub top: f32,
    pub right: f32,
    pub bottom: f32,
    pub left: f32,
}

pub struct StyleConfig {
    pub body: TextStyle,               // Default text style
    pub h1: TextStyle,
    pub h2: TextStyle,
    pub h3: TextStyle,
    pub h4: TextStyle,
    pub h5: TextStyle,
    pub h6: TextStyle,
    pub blockquote: BlockquoteStyle,
    pub code_block: CodeBlockStyle,
    pub code_inline: InlineCodeStyle,
    pub link: LinkStyle,
    pub list: ListStyle,
    pub table: TableStyle,
    pub image: ImageStyle,
    pub hr: HrStyle,
    pub callout: CalloutStyle,
    pub highlight: HighlightStyle,
    pub checklist: ChecklistStyle,
}

pub struct TextStyle {
    pub font_family: FontFamily,       // Serif, SansSerif, Monospace, or Custom(name)
    pub font_size: f32,                // Points
    pub line_height: f32,              // Multiplier (e.g., 1.5)
    pub color: Color,                  // RGB 0.0–1.0
    pub margin_top: f32,               // Space above in points
    pub margin_bottom: f32,            // Space below in points
}

pub enum FontFamily {
    Serif,                             // Times
    SansSerif,                         // Helvetica
    Monospace,                         // Courier
}

pub struct Color {
    pub r: f32,
    pub g: f32,
    pub b: f32,
}

pub struct BlockquoteStyle {
    pub text: TextStyle,
    pub border_left_width: f32,        // Points
    pub border_left_color: Color,
    pub padding_left: f32,
    pub background_color: Option<Color>,
}

pub struct CodeBlockStyle {
    pub text: TextStyle,               // Always uses Monospace
    pub background_color: Color,
    pub border_radius: f32,            // Visual only — approximated with clipping
    pub padding: Padding,
    pub show_language_label: bool,
}

pub struct InlineCodeStyle {
    pub font_family: FontFamily,       // Defaults to Monospace
    pub background_color: Option<Color>,
    pub padding_horizontal: f32,
}

pub struct LinkStyle {
    pub color: Color,
    pub underline: bool,
}

pub struct ListStyle {
    pub text: TextStyle,
    pub indent: f32,                   // Left indent per nesting level
    pub bullet_char: String,           // Default "•"
    pub number_format: NumberFormat,   // Period, Paren, or None
    pub item_spacing: f32,             // Space between items
}

pub enum NumberFormat {
    Period,                            // "1."
    Paren,                             // "1)"
}

pub struct ChecklistStyle {
    pub checked_char: String,          // Default "☑"
    pub unchecked_char: String,        // Default "☐"
    pub checked_text_color: Option<Color>,    // Optional dimmed/strikethrough for checked items
    pub checked_strikethrough: bool,
}

pub struct HighlightStyle {
    pub background_color: Color,       // Default yellow
    pub padding_horizontal: f32,
}

pub struct TableStyle {
    pub header_background: Color,
    pub header_text: TextStyle,
    pub cell_text: TextStyle,
    pub cell_padding: Padding,
    pub border_width: f32,
    pub border_color: Color,
    pub stripe_color: Option<Color>,   // Alternating row background
}

pub struct ImageStyle {
    pub max_width_ratio: f32,          // 0.0–1.0, fraction of content width
    pub caption_text: TextStyle,
    pub alignment: HorizontalAlign,
}

pub struct HrStyle {
    pub width_ratio: f32,              // Fraction of content width
    pub thickness: f32,
    pub color: Color,
    pub margin_vertical: f32,
}

pub struct CalloutStyle {
    pub text: TextStyle,
    pub background_color: Color,
    pub border_left_width: f32,
    pub border_left_color: Color,
    pub padding: Padding,
    pub emoji_size: f32,
}

pub struct Padding {
    pub top: f32,
    pub right: f32,
    pub bottom: f32,
    pub left: f32,
}

pub enum HorizontalAlign { Left, Center, Right }
pub enum Orientation { Portrait, Landscape }
pub enum UnknownNodeBehavior { Skip, Placeholder }

pub struct HeaderFooter {
    pub left: Option<String>,
    pub center: Option<String>,
    pub right: Option<String>,
    pub font_size: f32,
    pub color: Color,
    // Supported variables: {page}, {pages}, {title}, {date}
}
```

### 4.3 Image Store

Images are provided externally. The module never fetches URLs — the caller is responsible for resolving image sources to bytes.

```rust
pub struct ImageStore {
    images: HashMap<String, ImageData>,
}

pub struct ImageData {
    pub bytes: Vec<u8>,                // Raw JPEG or PNG bytes
    pub format: ImageFormat,
    pub width: u32,                    // Pixels
    pub height: u32,                   // Pixels
}

pub enum ImageFormat {
    Jpeg,
    Png,
}

impl ImageStore {
    pub fn new() -> Self { ... }
    pub fn add(&mut self, src: &str, data: ImageData) { ... }
    pub fn get(&self, src: &str) -> Option<&ImageData> { ... }
}
```

### 4.4 Errors

```rust
#[derive(Debug)]
pub enum PdfError {
    /// Lexical JSON is malformed or has an unexpected structure.
    InvalidDocument(String),

    /// A referenced image was not found in the ImageStore.
    MissingImage { src: String },

    /// Content element is too large to fit on a single page.
    ContentOverflow { element: String },

    /// PDF object limit exceeded.
    DocumentTooLarge,

    /// Internal encoding or compression error.
    EncodingError(String),
}
```

### 4.5 Default Configuration

```rust
impl Default for PdfConfig {
    fn default() -> Self {
        PdfConfig {
            page: PageConfig {
                size: PageSize::A4,
                margins: Margins { top: 72.0, right: 72.0, bottom: 72.0, left: 72.0 },
                orientation: Orientation::Portrait,
            },
            style: StyleConfig::default(),
            header: None,
            footer: Some(HeaderFooter {
                left: None,
                center: None,
                right: Some("{page}".into()),
                font_size: 9.0,
                color: Color { r: 0.5, g: 0.5, b: 0.5 },
            }),
            unknown_node: UnknownNodeBehavior::Skip,
            title: None,
            author: None,
        }
    }
}
```

Default style values follow typographic conventions: body 11pt Serif with 1.5 line height, h1 24pt bold, h2 20pt bold, h3 16pt bold, etc.

## 5. WASM Bindings

The WASM layer is a thin wrapper over the core API. It handles JS↔Rust type conversion and nothing else.

```rust
// src/wasm.rs
use wasm_bindgen::prelude::*;
use serde_wasm_bindgen;

/// Generate PDF bytes from a Lexical editor state document.
///
/// Arguments:
///   doc: Lexical EditorState JSON object (as returned by editor.getEditorState().toJSON())
///   config: Optional PdfConfig object (uses defaults if omitted)
///   images: Optional map of { [src: string]: Uint8Array }
///
/// Returns: Uint8Array of PDF bytes
#[wasm_bindgen]
pub fn generate_pdf(
    doc: JsValue,
    config: Option<JsValue>,
    images: Option<JsValue>,
) -> Result<Vec<u8>, JsValue> { ... }

/// Returns the default PdfConfig as a JS object.
/// Callers can inspect or spread this to create partial overrides.
#[wasm_bindgen]
pub fn default_config() -> JsValue { ... }
```

### 5.1 JavaScript Usage

```typescript
import init, { generate_pdf, default_config } from 'lexical-pdf-wasm';

await init();

// Get the Lexical editor state as JSON
const editorState = editor.getEditorState().toJSON();

// Minimal — just a Lexical document
const pdfBytes = generate_pdf(editorState);

// With config overrides
const config = {
  ...default_config(),
  page: { size: 'Letter', margins: { top: 72, right: 72, bottom: 72, left: 72 } },
  title: 'My Document',
};

// With images pre-fetched (keyed by src URL from image nodes)
const imageBytes = await fetch(imageUrl).then(r => r.arrayBuffer());
const images = {
  '/images/photo.jpg': new Uint8Array(imageBytes),
};

const pdfBytes = generate_pdf(editorState, config, images);

// Use the result
const blob = new Blob([pdfBytes], { type: 'application/pdf' });
const url = URL.createObjectURL(blob);
window.open(url);
```

### 5.2 Build Target

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib", "rlib"]     # cdylib for WASM, rlib for Rust consumers

[features]
default = []
wasm = ["wasm-bindgen", "serde-wasm-bindgen", "console_error_panic_hook"]
cli = ["clap"]
```

Build commands:

```sh
# WASM (ES module, no bundler needed)
wasm-pack build --target web --features wasm

# CLI binary
cargo build --release --features cli --bin lexical-pdf-wasm

# Library (for other Rust crates)
# Just add as dependency — default features, no flags needed
```

## 6. CLI Interface

```
lexical-pdf-wasm [OPTIONS] [INPUT]

Arguments:
  [INPUT]   Lexical JSON file (reads stdin if omitted or "-")

Options:
  -o, --output <FILE>        Output PDF file (writes stdout if omitted)
  -c, --config <FILE>        JSON config file (uses defaults if omitted)
  -i, --images-dir <DIR>     Directory to resolve relative image paths
  -s, --page-size <SIZE>     Page size: a4, letter, legal [default: a4]
  -m, --margins <POINTS>     Uniform margin in points [default: 72]
      --landscape            Landscape orientation
      --title <TITLE>        PDF document title
      --author <AUTHOR>      PDF document author
  -h, --help                 Print help
  -V, --version              Print version
```

### CLI Examples

```sh
# Pipe from stdin, write to file
cat post.json | lexical-pdf-wasm -o post.pdf

# File to file with options
lexical-pdf-wasm post.json -o post.pdf --page-size letter --title "My Post"

# With image directory
lexical-pdf-wasm post.json -o post.pdf -i ./assets/images/

# With full config
lexical-pdf-wasm post.json -o post.pdf -c pdf-config.json
```

In CLI mode, image `src` values from image nodes are resolved against `--images-dir` (or the current directory). The CLI reads the image files, detects JPEG/PNG from file headers, and populates the `ImageStore` automatically.

## 7. Layout Engine

The layout engine is the bridge between Lexical semantics and PDF geometry. It operates in two phases:

### 7.1 Phase 1: Lexical Node Tree → Layout Elements

The `walker` module recursively traverses the Lexical node tree and emits a flat list of layout elements. Unlike MobileDoc's flat section/marker model, Lexical uses a true tree structure — the walker handles recursive descent through nested nodes.

```rust
pub enum LayoutElement {
    Heading {
        level: u8,                      // 1–6
        spans: Vec<StyledSpan>,
        alignment: HorizontalAlign,
    },
    Paragraph {
        spans: Vec<StyledSpan>,
        alignment: HorizontalAlign,
        indent: u32,
    },
    Blockquote {
        spans: Vec<StyledSpan>,
    },
    List {
        ordered: bool,
        items: Vec<ListItem>,
    },
    CodeBlock {
        code: String,
        language: Option<String>,
    },
    Table {
        col_widths: Option<Vec<f32>>,
        rows: Vec<TableRow>,
    },
    Image {
        src: String,
        alt: Option<String>,
        caption: Option<String>,
        width: Option<u32>,
        height: Option<u32>,
    },
    HorizontalRule,
    Callout {
        emoji: Option<String>,
        text: Vec<StyledSpan>,
        callout_type: Option<String>,
    },
    Spacer {
        height: f32,
    },
}

pub struct ListItem {
    pub spans: Vec<StyledSpan>,
    pub children: Vec<LayoutElement>,   // For nested lists
    pub checked: Option<bool>,          // For checklists
}

pub struct TableRow {
    pub cells: Vec<TableCell>,
    pub is_header: bool,
}

pub struct TableCell {
    pub content: Vec<LayoutElement>,    // Cells can contain paragraphs, lists, etc.
    pub col_span: u32,
    pub row_span: u32,
    pub background_color: Option<String>,
}

pub struct StyledSpan {
    pub text: String,
    pub bold: bool,
    pub italic: bool,
    pub underline: bool,
    pub strikethrough: bool,
    pub code: bool,
    pub superscript: bool,
    pub subscript: bool,
    pub highlight: bool,
    pub link: Option<String>,           // URL if this is a link
}
```

The walker converts the Lexical `TextNode.format` bitmask into the boolean fields on `StyledSpan`. For `LinkNode`s, it walks the link's children and sets the `link` field on each resulting span. This decouples the Lexical node structure from the rest of the pipeline.

### 7.2 Phase 2: Layout Elements → Positioned Boxes

The layout engine takes the flat element list and the `PdfConfig`, then produces positioned boxes ready for PDF rendering:

1. **Measure** each element's height given the available width (after margins)
2. **Wrap text** into lines using font metrics
3. **Paginate** — assign elements to pages, inserting page breaks when content exceeds the page frame
4. **Position** — calculate absolute (x, y) coordinates for each box on its page

```rust
pub struct Page {
    pub number: usize,
    pub boxes: Vec<PositionedBox>,
}

pub struct PositionedBox {
    pub x: f32,
    pub y: f32,
    pub width: f32,
    pub height: f32,
    pub content: BoxContent,
}

pub enum BoxContent {
    TextLines(Vec<TextLine>),
    Image { data_ref: String, width: f32, height: f32 },
    Rect { fill: Option<Color>, stroke: Option<(Color, f32)> },
    Line { x2: f32, y2: f32, color: Color, width: f32 },
    Link { url: String, rect: (f32, f32, f32, f32) },
}
```

### 7.3 Pagination Rules

- **Headings**: Never orphaned at bottom of page. If a heading would be the last element on a page with no room for at least 2 lines of following content, it moves to the next page.
- **Paragraphs**: If a paragraph splits across pages, at least 2 lines must remain on each side (widow/orphan control).
- **Tables**: Rows are kept together. If a row doesn't fit, it starts a new page. The header row is repeated on continuation pages.
- **Code blocks**: Kept together if they fit on a single page. If they exceed a page, they split at line boundaries.
- **Images**: Never split. If an image doesn't fit, it moves to the next page. If it's larger than a page, it's scaled down to fit.
- **Lists**: Individual items are kept together. The list itself can split between items.

## 8. PDF Generation

### 8.1 PDF Version and Features

- PDF 1.4 (widely compatible)
- Content streams compressed with FlateDecode (zlib)
- JPEG images embedded with DCTDecode (passthrough, no re-encoding)
- PNG images embedded with FlateDecode (raw RGB extracted, alpha discarded)
- Link annotations for link nodes
- Document metadata: Title, Author, CreationDate

### 8.2 Font Strategy

**Phase 1 (initial implementation)**: Use the 14 standard PDF fonts. No embedding required — every PDF viewer has these built in.

| FontFamily | Regular | Bold | Italic | BoldItalic |
|------------|---------|------|--------|------------|
| Serif | Times-Roman | Times-Bold | Times-Italic | Times-BoldItalic |
| SansSerif | Helvetica | Helvetica-Bold | Helvetica-Oblique | Helvetica-BoldOblique |
| Monospace | Courier | Courier-Bold | Courier-Oblique | Courier-BoldOblique |

Font metrics (character widths) are compiled into the binary as static tables, same approach as `wasm-pdf`.

**Phase 2 (future)**: Support TrueType font embedding for custom fonts and full Unicode. This requires:
- TTF/OTF parsing (subset of tables: `cmap`, `head`, `hhea`, `hmtx`, `maxp`, `name`, `post`, `glyf`, `loca`)
- Font subsetting (only embed glyphs actually used)
- CIDFont/ToUnicode CMap for Unicode mapping
- This is a significant effort and should be a separate milestone.

### 8.3 Text Encoding

- **WinAnsi encoding** for standard fonts (covers Latin-1 + common typographic characters)
- Characters outside WinAnsi are replaced with `?` (with a warning in debug builds)
- Special characters escaped in PDF strings: `\`, `(`, `)`

### 8.4 Object ID Space

Use `u32` for object IDs (not `u16` as in wasm-pdf) to support large documents with many images.

## 9. Dependencies

| Crate | Purpose | Notes |
|-------|---------|-------|
| `serde` + `serde_derive` | Deserialization of Lexical state and config | |
| `flate2` | Zlib compression for PDF streams | Replaces `deflate` — more maintained, `miniz_oxide` backend |
| `serde_json` | Lexical JSON parsing | Core dependency |
| `serde-wasm-bindgen` | JS↔Rust type conversion | Feature-gated behind `wasm` |
| `wasm-bindgen` | WASM exports | Feature-gated behind `wasm` |
| `console_error_panic_hook` | Panic → console.error in browser | Feature-gated behind `wasm` |
| `clap` | CLI argument parsing | Feature-gated behind `cli` |

**Intentionally excluded**:
- `regex` — hand-written parser for text tags (smaller WASM binary)
- `lazy_static` — use `std::sync::LazyLock` (Rust 1.80+)
- `base64` — only needed if accepting base64 image strings; prefer raw bytes
- `image` — too heavy for WASM; image format detection done via magic bytes

## 10. Error Handling

All public functions return `Result<T, PdfError>`. The module never panics in release builds. The WASM layer converts `PdfError` to `JsValue` error strings.

Missing images produce `PdfError::MissingImage` by default. This can be made non-fatal via config:

```rust
pub enum MissingImageBehavior {
    Error,                  // Return PdfError::MissingImage (default)
    Placeholder,            // Render a bordered box with alt text
    Skip,                   // Skip the image entirely
}
```

## 11. Testing Strategy

### 11.1 Unit Tests

- **Lexical parser**: Round-trip serialization, edge cases (empty paragraphs, deeply nested lists, unknown node types)
- **Text format bitmask**: Verify bitmask decoding produces correct styled spans for all combinations
- **Tree walker**: Verify recursive descent through nested structures (tables with paragraphs, lists with nested lists)
- **Text wrapping**: Line break positions for various widths, fonts, and content
- **Font metrics**: Character width calculations match reference values

### 11.2 Integration Tests

- **Fixture-based**: A set of Lexical JSON fixtures covering all node types. Each fixture has a corresponding snapshot of the expected PDF bytes.
- **Regression**: Any bug fix adds a fixture that reproduces the issue.

### 11.3 Visual Validation

- Generate PDFs from fixtures and render to PNG using an external tool (e.g., `pdftoppm`) for visual diff in CI
- Not a hard gate — used for manual review of layout changes

### 11.4 WASM Tests

- `wasm-pack test --headless --chrome` for browser-environment tests
- Verify the JS API matches TypeScript type declarations

## 12. Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| WASM binary size | < 200 KB gzipped | No regex, minimal dependencies |
| Simple document (5 paragraphs) | < 5 ms | Measured in browser, excludes init |
| Complex document (50 nodes, 10 images) | < 50 ms | Measured in browser |
| Memory usage | < 10 MB for typical documents | No unbounded buffers |

## 13. Integration with Editor

The editor uses Lexical and can export its state directly as JSON. The integration path:

1. User clicks "Export to PDF"
2. Editor exports current state via `editor.getEditorState().toJSON()`
3. For any image nodes, fetch the image URLs and collect as `Uint8Array`
4. Call `generate_pdf(editorState, config, images)`
5. Create a `Blob` and trigger download

```typescript
// src/lib/export-pdf.ts
import init, { generate_pdf } from 'lexical-pdf-wasm';

export async function exportToPdf(editor: LexicalEditor): Promise<Blob> {
    await init();

    const editorState = editor.getEditorState().toJSON();
    const images = await collectImages(editorState);
    const config = {
        title: extractTitle(editorState),
        footer: { right: '{page}' },
    };

    const bytes = generate_pdf(editorState, config, images);
    return new Blob([bytes], { type: 'application/pdf' });
}

async function collectImages(state: SerializedEditorState): Promise<Record<string, Uint8Array>> {
    const images: Record<string, Uint8Array> = {};
    // Walk the node tree, find image nodes, fetch their src URLs
    const walk = (node: any) => {
        if (node.type === 'image' && node.src) {
            // Queue image for fetching
        }
        if (node.children) {
            node.children.forEach(walk);
        }
    };
    walk(state.root);
    // ... fetch all queued images in parallel
    return images;
}
```

## 14. Non-Goals

The following are explicitly out of scope for this module:

- **HTML rendering**: This module does not parse or render HTML. It works with Lexical's structured JSON format only.
- **CSS styling**: No CSS parsing. The `style` field on `TextNode` is only used for simple inline color extraction. Complex CSS is ignored. Styling is controlled via `PdfConfig`.
- **Network requests**: The module never fetches URLs. Callers provide image bytes.
- **Interactive PDF features**: No forms, JavaScript, or multimedia embedding.
- **Accessibility (PDF/UA)**: Not in initial scope. Tagged PDF for accessibility is a future consideration.
- **Right-to-left text**: Not supported with built-in PDF fonts. Requires font embedding (Phase 2).
- **Syntax highlighting in code blocks**: Code is rendered in monospace with a background color but no per-token coloring. The `highlightType` field on `CodeHighlightNode` is not used for color rendering in Phase 1. Callers can pre-render highlighted code as an image if needed.
- **MobileDoc conversion**: This module accepts Lexical JSON directly. There is no intermediate MobileDoc step.

## 15. Milestones

### M1: Core Text Rendering
- Lexical JSON parser and tree walker
- Paragraph, heading, and blockquote rendering
- All inline formatting (bold, italic, underline, strikethrough, code, highlight, sub, sup)
- Link nodes with PDF annotations
- Line break handling
- Page breaks and pagination
- CLI and WASM builds working

### M2: Rich Content
- List rendering (bullet, numbered, checklist) with nesting support
- Table rendering with header detection, column spans, and row spans
- Code block rendering with language label and background
- Horizontal rule
- Image embedding (JPEG + PNG) via image custom nodes
- Image with caption

### M3: Polish
- Header/footer with page numbers and variables
- Document metadata (title, author, date)
- Default config that produces good-looking output
- Callout custom node rendering
- Unknown node placeholder behavior
- Missing image behavior options
- Paragraph alignment (left, center, right, justify)
- Indent support

### M4: Integration
- Editor export action
- Image pre-fetching helper for browser context
- TypeScript type declarations published alongside WASM package
