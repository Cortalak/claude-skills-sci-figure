# Figure JSON Schema Reference

This document defines the JSON structure used as the intermediate representation between paper text and SVG output.

## Top-Level Structure

```json
{
  "figure_meta": { ... },
  "canvas": { ... },
  "elements": [ ... ],
  "connectors": [ ... ],
  "groups": [ ... ],
  "annotations": [ ... ],
  "legend": { ... }
}
```

## figure_meta

Metadata about the figure.

```json
{
  "figure_meta": {
    "figure_id": "fig2",
    "title": "miRNA extraction and sequencing workflow",
    "caption": "Overview of the urinary miRNA processing pipeline from sample collection through bioinformatic analysis.",
    "figure_type": "flowchart | pathway | schematic | datavis_placeholder",
    "orientation": "landscape | portrait",
    "panels": ["a", "b"] 
  }
}
```

- `panels`: optional. If present, each element must declare which panel it belongs to via `panel_id`.

## canvas

Defines the drawing area.

```json
{
  "canvas": {
    "width": 800,
    "height": 600,
    "background": "#FFFFFF",
    "margin": 40,
    "grid_snap": 20
  }
}
```

- `grid_snap`: optional alignment grid (helps keep things tidy). Elements round to nearest multiple.

## elements

Array of visual nodes/shapes. Every visible thing that isn't a connector or annotation.

```json
{
  "elements": [
    {
      "id": "node_urine_collection",
      "type": "rectangle | ellipse | diamond | hexagon | circle | custom_path",
      "label": "Urine Collection",
      "sublabel": "n = 200",
      "x": 400,
      "y": 80,
      "width": 160,
      "height": 50,
      "rx": 5,
      "fill": "#56B4E9",
      "stroke": "#000000",
      "stroke_width": 1.5,
      "stroke_dash": null,
      "font_size": 11,
      "font_weight": "bold | normal",
      "font_style": "normal | italic",
      "text_color": "#000000",
      "group_id": "sample_prep",
      "panel_id": "a",
      "confidence": "high | low",
      "notes": "Optional internal note about this element, not rendered"
    }
  ]
}
```

### Element type conventions

| Type | Use for | Default rx |
|------|---------|-----------|
| `rectangle` | Process steps, procedures, entities | 5 |
| `ellipse` | Start/end, biological entities (genes, proteins) | — |
| `diamond` | Decision/branch points | 0 |
| `hexagon` | External inputs (reagents, instruments) | 0 |
| `circle` | Small markers (phosphorylation, modifications) | — |
| `custom_path` | Anything else — provide `path_d` with SVG path data | — |

### Double borders

For key outputs/results, add:
```json
"border_style": "double"
```

### Dashed borders

For optional/hypothetical elements:
```json
"stroke_dash": "5,3"
```

## connectors

Arrows and lines between elements.

```json
{
  "connectors": [
    {
      "id": "conn_collect_to_extract",
      "from": "node_urine_collection",
      "to": "node_rna_extraction",
      "type": "solid_arrow | dashed_arrow | inhibition_bar | bidirectional",
      "label": "4°C, 2h",
      "label_position": "middle | start | end",
      "stroke": "#000000",
      "stroke_width": 1.5,
      "path_style": "straight | orthogonal | curved",
      "waypoints": []
    }
  ]
}
```

- `waypoints`: optional array of `[x, y]` intermediate points for complex routing
- `inhibition_bar`: flat T-shaped end instead of arrowhead
- `label` on connectors: use for durations, conditions, quantities

## groups

Visual grouping (bounding boxes with labels).

```json
{
  "groups": [
    {
      "id": "sample_prep",
      "label": "Sample Preparation",
      "label_position": "top-left | top-center | bottom-center",
      "members": ["node_urine_collection", "node_rna_extraction", "node_qc"],
      "fill": "#DDDDDD",
      "fill_opacity": 0.15,
      "stroke": "#999999",
      "stroke_dash": "4,2",
      "padding": 15
    }
  ]
}
```

Groups auto-compute their bounding box from member positions + padding. Useful for:
- Cellular compartments (nucleus, cytoplasm, extracellular)
- Experimental phases (prep, analysis, validation)
- Treatment arms in study designs

## annotations

Text labels, brackets, callouts that aren't attached to specific elements.

```json
{
  "annotations": [
    {
      "id": "ann_stats",
      "type": "text | bracket | callout | scale_bar",
      "content": "*** p < 0.001",
      "x": 500,
      "y": 300,
      "font_size": 9,
      "font_style": "italic",
      "text_color": "#000000",
      "bracket_from": "node_control_bar",
      "bracket_to": "node_treatment_bar"
    }
  ]
}
```

Annotation types:
- `text`: free-floating label
- `bracket`: horizontal bracket connecting two elements (for statistical comparisons)
- `callout`: text with a line pointing to a specific coordinate
- `scale_bar`: for schematics that need spatial reference

## legend

Optional legend box.

```json
{
  "legend": {
    "position": "bottom-right | bottom-left | top-right | custom",
    "x": 620,
    "y": 500,
    "entries": [
      {
        "symbol": "solid_arrow",
        "color": "#000000",
        "label": "Direct activation"
      },
      {
        "symbol": "dashed_arrow",
        "color": "#000000",
        "label": "Indirect effect"
      },
      {
        "symbol": "rectangle",
        "color": "#56B4E9",
        "label": "Processing step"
      }
    ]
  }
}
```

## Soft but Lively Palette

Default working colors — elegant with just enough saturation to feel alive. Pastel with a pulse.

| Name | Hex | Common use |
|------|-----|-----------|
| Near Black | #2D2D2D | Text, outlines |
| Dark Gray | #5A5A5A | Sublabels, secondary text |
| Soft Orange | #E6B47C | Highlight, group A |
| Soft Blue | #90BCDF | Default fill, group B |
| Soft Teal | #70BAA6 | Success, group C |
| Soft Yellow | #F1DF8E | Caution, emphasis |
| Muted Blue | #7499C1 | Secondary, group D |
| Soft Vermillion | #D29583 | Alert, group E |
| Soft Mauve | #C499BA | Supplementary, group F |
| Light Gray | #EDEDED | Backgrounds |
| White | #FFFFFF | Canvas, fills |

## Coordinate System

- Origin (0,0) is top-left
- Default canvas is 800×600 (landscape) or 600×800 (portrait)
- Element positions refer to center point
- All positions in pixels relative to canvas (not normalized 0-1 range — actual pixel coords within the viewBox)

## Validation Checklist

Before presenting JSON to the user, verify:
- [ ] Every element has a unique `id`
- [ ] Every connector references valid `from` and `to` element IDs
- [ ] No elements overlap (check position + size)
- [ ] Group members all exist in elements array
- [ ] Colors are from the palette (unless user specified custom)
- [ ] Labels are concise (< 30 chars for element labels)
- [ ] Figure type matches the content

## Illustrative Elements

For illustrative/BioRender-style figures, elements can include cartoon biological objects. These use the same base element schema but with `type: "illustration"` and an `illustration_type` field that tells the SVG renderer what to draw.

```json
{
  "id": "illus_urine_tube",
  "type": "illustration",
  "illustration_type": "urine_tube | tissue_block | ihc_slide | exosome | mirna_hairpin | dna_helix | kidney | bladder | prostate | t_cell | treg_cell | killer_t_cell | macrophage | antibody | pdl1_receptor | sequencer | scanner | gear_ml | heatmap_matrix | oncoprint_matrix | cell_cluster",
  "label": "Urine",
  "sublabel": "EV-derived miRNAs",
  "x": 100,
  "y": 200,
  "width": 60,
  "height": 90,
  "fill": "#E8BF8B",
  "details": {
    "contents": ["exosome", "exosome", "exosome"],
    "cap_color": "#C4A060",
    "liquid_level": 0.7
  },
  "group_id": "sample_prep",
  "notes": "Amber tube with floating exosomes inside"
}
```

### Supported illustration_type values

| Type | What it draws | Typical use |
|------|--------------|-------------|
| `urine_tube` | Amber tube with cap, liquid level, optional floating exosomes | Sample collection |
| `tissue_block` | 3D FFPE block with cross-section lines | Tissue source |
| `ihc_slide` | Glass slide with DAB-brown and hematoxylin-purple cells | IHC staining |
| `exosome` | Small circle with lipid bilayer border | EV biology |
| `mirna_hairpin` | Hairpin loop shape | miRNA molecules |
| `dna_helix` | Simplified double helix with rungs | Genomics |
| `kidney` | Simplified bean-shaped organ | RCC context |
| `bladder` | Ellipse with urethra | UC context |
| `prostate` | Rounded triangular gland | PCa context |
| `t_cell` | Circle with nucleus + TCR | Immune — CD3+ |
| `killer_t_cell` | Circle with cytotoxic granules | Immune — CD8+ |
| `treg_cell` | Circle with suppressive aura (dashed ring) | Immune — FOXP3+ |
| `macrophage` | Irregular amoeboid shape | Innate immunity |
| `antibody` | Y-shaped | Immunology |
| `pdl1_receptor` | Membrane segment with protruding receptors | Immune checkpoint |
| `sequencer` | Box with screen (instrument) | NGS |
| `scanner` | Flat box with lens | Slide scanning |
| `gear_ml` | Gear/cog icon | ML model |
| `heatmap_matrix` | Grid of colored cells with row/column labels | Expression data |
| `oncoprint_matrix` | Binary colored grid (mutation present/absent) | Genomic alterations |
| `cell_cluster` | Group of overlapping circles | Tumor or tissue |

The `details` object is free-form and specific to each illustration type. It provides rendering hints (e.g., number of exosomes, staining colors, granule count). The renderer uses sensible defaults if `details` is omitted.
