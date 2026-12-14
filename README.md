# OrthTriad on Halo

Public source mirror of the OrthTriad writeup for the White Circle Halo 1.3.1 competition: three locked H200 optimization tracks (`opt-hf`, `opt-meta`, `opt-inkling`), `Muse-Glimmer-30B` offline DAPO post-training (`ft-meta`), 198,655-event multimodal White Circle telemetry, and 59 verified Lean 4 proofs.

- **Live Hugging Face Space:** [ahrazzle/halo-orthtriad-writeup](https://huggingface.co/spaces/ahrazzle/halo-orthtriad-writeup) (mirrored commit `83eb0029d408`, `2026-12-14T07:46:57Z`)
- **Public Competition Fork:** [ahrazzle/halo](https://github.com/ahrazzle/halo) (`opt-hf`, `opt-meta`, `opt-inkling`)
- **Companion Telemetry Showcase:** [Foundation-0/wc-showcase](https://github.com/Foundation-0/wc-showcase)
- **Team Lead:** `@ahrazzle`

## Contents

- [index.html](index.html) and [style.css](style.css) — standalone static writeup with inline SVGs and zero external build step.
- [SPACE_README.md](SPACE_README.md) — verbatim Hugging Face Space card and YAML frontmatter.
- [data/space_data.json](data/space_data.json) — structured benchmark tables, White Circle telemetry aggregates, and track metadata.
- `tracks/*.html` — standalone track pages (`opt-hf`, `opt-meta`, `opt-inkling`, `opt-gemma`, `opt-gpt-oss`, `opt-mistral`, `opt-nemotron`, `ft-meta`, `ft-gemma`).
- `receipts/*.json` — 17 SHA-256 verification receipts (3-repeat H200 and CPU16 comparisons, 3-seed post-training receipts, White Circle multimodal study, and Lean 4 certificates).

No model weights, credentials, or private repository references are included.

## License

Apache License 2.0. See [LICENSE](LICENSE).
