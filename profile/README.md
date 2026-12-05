# Typographia

Typesetting engines and PDF tooling.

## Workspaces

The two unified development workspaces hold every crate as a git submodule:

- [typographia/prelum](https://github.com/typographia/prelum) — Prelum, a
  clean-room TeX engine.
- [typographia/torcular](https://github.com/typographia/torcular) — Torcular, a
  PDF engine and reader.

## Projects

- **Prelum** — a clean-room TeX engine: input and expansion, box/glue,
  Knuth–Plass line breaking, DVI and SVG.
- **Torcular** — a PDF engine and reader: page-object interpretation,
  display list, CPU/GPU/SVG rendering, and optional translation overlays.

## Principles

- Reader-first; layout kernels stay reusable.
- Region/char-level document model, not page-image hacks.
- Permissive licensing (MIT OR Apache-2.0).
