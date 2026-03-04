# sci-figure-gen

A Claude skill for generating publication-quality scientific figures from manuscript text.

**Text → JSON → SVG** — like reverse transcription for figures. The JSON intermediate is your source of truth: structured, editable, reproducible. The SVG is just a view of it.

## What it does

Paste your paper text, tell Claude which figure you want, and get:
1. A structured JSON describing every visual element
2. A clean SVG rendering ready for journal submission or as a BioRender blueprint

Then iterate: tweak the JSON → re-render → repeat until perfect.

## Examples

| Figure | Description |
|--------|-------------|
| ![Fig 4a](examples/fig4a_genomic_prediction.svg) | Genomic alteration prediction from urinary miRNA |
| ![Fig 5a](examples/fig5a_immune_prediction.svg) | Immune cell infiltration prediction framework |
| ![Fig 6a](examples/fig6a_urine_vs_serum.svg) | Urine vs serum miRNA comparison |

## Features

- **Forward mode**: paper text → JSON → SVG
- **Reverse mode**: existing figure image → JSON → SVG (recreate & iterate)
- **Diagram + Illustrative** figure types (box diagrams AND cartoon BioRender-style)
- **Print-first typography**: all text 10pt+, survives shrinking to 89mm single-column
- **Information-dense layouts**: packed like a real journal figure, no wasted space
- **Paper-wide style config**: `style.json` locks palette + fonts across all figures
- **Auto figure legend generator**: generates legend text from JSON
- **Journal presets**: Nature, Cell, Science, PNAS, Lancet, NEJM dimension constraints
- **Servier Medical Art integration**: optional CC BY 4.0 biomedical icons
- **Colorblind-safe palette**: soft but alive — pastel with a pulse

### Palette

![Palette](examples/palette.svg)

## Installation

1. Download `sci-figure-gen.skill` from [Releases](../../releases)
2. In Claude → Settings → Profile → Skills → Upload skill
3. Start a conversation: *"Here's my methods section, generate figure 2"*

Or manually: copy `SKILL.md` and the `references/` folder into your Claude skills directory.

## Usage

### Basic: text → figure
```
User: Here's paragraph 3 of my methods. Generate figure 1a — 
      the sample processing workflow.

Claude: [reads SKILL.md] → generates JSON → renders SVG → presents both
```

### Iterate
```
User: Make the tissue block bigger and move the ML gear to the right.

Claude: [updates JSON, shows diff] → re-renders SVG
```

### Reverse mode
```
User: [uploads existing figure image] Recreate this as editable JSON.

Claude: [analyzes image] → generates JSON → renders clean SVG
```

### Style consistency
```
User: Use the same style as fig 4a for this new figure.

Claude: [loads style.json from previous figure] → applies palette + fonts
```

### Journal targeting
```
User: This is for Nature, single column.

Claude: Sets canvas to 89mm (1051px at 300 DPI), enforces 5pt+ fonts,
        lowercase bold panel labels.
```

## File structure

```
sci-figure-gen/
├── SKILL.md                           # Main skill instructions (~450 lines)
├── references/
│   ├── json-schema.md                 # Full JSON schema + illustrative element types
│   └── journal-templates.md           # Nature, Cell, Science, PNAS, etc. specs
└── examples/
    ├── fig4a_genomic_prediction.svg   # Illustrative: genomic alteration prediction
    ├── fig5a_immune_prediction.svg    # Illustrative: immune cell infiltration
    ├── fig6a_urine_vs_serum.svg      # Illustrative: urine vs serum comparison
    └── palette.svg                    # Default color palette
```

## Design philosophy

1. **JSON is the figure.** The SVG is just a rendering. Every edit goes through JSON first.
2. **Print-first.** Design for 89mm column width. If text can't survive that, it goes in the legend.
3. **Dense by default.** Journal space is expensive. Pack information, minimize dead zones.
4. **Soft but alive.** Desaturated palette that's elegant but distinguishable — not washed out.
5. **Blueprint, not final art.** This generates composition guides. Take them to BioRender/Illustrator for the final polish.

## Supported figure types

| Type | Use case |
|------|----------|
| `flowchart` | Sequential processes, pipelines |
| `pathway` | Signaling cascades, molecular pathways |
| `schematic` | Study designs, experimental overviews |
| `illustrative` | BioRender-style cartoon figures with biological icons |
| `datavis_placeholder` | Chart skeletons with axes and dummy data |

## Illustrative elements

The skill can draw cartoon versions of 21+ biological objects:

`urine_tube` · `tissue_block` · `ihc_slide` · `exosome` · `mirna_hairpin` · `dna_helix` · `kidney` · `bladder` · `prostate` · `t_cell` · `killer_t_cell` · `treg_cell` · `macrophage` · `antibody` · `pdl1_receptor` · `sequencer` · `scanner` · `gear_ml` · `heatmap_matrix` · `oncoprint_matrix` · `cell_cluster`

See `references/json-schema.md` for the full schema.

## License

MIT — do whatever you want with it.

## Credits

- Palette inspired by [Wong 2011, Nature Methods](https://www.nature.com/articles/nmeth.1618)
- Optional icons from [Servier Medical Art](https://smart.servier.com/) (CC BY 4.0)
- Built with [Claude](https://claude.ai) skills system by Anthropic

---

*Made by a guy who got tired of staring at blank BioRender canvases at 11pm.*
