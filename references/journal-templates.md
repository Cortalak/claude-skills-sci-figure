# Journal Figure Template Presets

Reference file for journal-specific figure dimensions and requirements. Read this when the user specifies a target journal.

## Conversion

At 300 DPI (standard print resolution):
- 1 mm = 11.81 px
- 89 mm ≈ 1051 px
- 183 mm ≈ 2161 px

For screen-first workflows (which is most of the time), use a 3:1 scale reduction — so 1051 px print → ~350 px screen equivalent. But always set the SVG `viewBox` to the full print dimension so it scales losslessly.

## Presets

### Nature / Nature Methods / Nature Medicine
- Single column: 89 mm (1051 px)
- Double column: 183 mm (2161 px)
- Full page height max: 247 mm (2917 px)
- Minimum font: 5 pt (but 7pt+ recommended for readability)
- Font: Arial, Helvetica, or Nature's custom sans
- Max file size: 10 MB per figure
- Color: RGB for online, CMYK for print (but RGB SVGs are fine for drafts)
- Line weight minimum: 0.5 pt
- Notes: Panels labeled **a**, **b**, **c** (lowercase bold). No periods. Panel letters placed top-left outside the panel area.

### Cell / Cell Reports / Cell Systems
- Single column: 85 mm (1004 px)
- 1.5 column: 114 mm (1346 px)
- Double column: 174 mm (2055 px)
- Full page height max: 234 mm (2763 px)
- Minimum font: 6 pt
- Font: Arial or Helvetica
- Color: RGB
- Notes: Panels labeled **(A)**, **(B)**, **(C)** (uppercase bold in parentheses). Graphical abstracts are a specific 1344×756 px format.

### Science / Science Advances
- Single column: 55 mm (650 px)
- Double column: 115 mm (1358 px)
- Full page: 174 mm (2055 px)
- Minimum font: 6 pt
- Font: Helvetica
- Notes: Very tight single-column. Favor double-column or full-page for complex figures. Panels labeled **(A)**, **(B)** uppercase.

### PNAS
- Single column: 87 mm (1028 px)
- 1.5 column: 114 mm (1346 px)
- Double column: 178 mm (2102 px)
- Full page height max: 232 mm (2740 px)
- Minimum font: 6 pt
- Font: Helvetica or Arial

### The Lancet / Lancet Oncology
- Single column: 89 mm (1051 px)
- Double column: 183 mm (2161 px)
- Minimum font: 8 pt (strict — they reject below this)
- Font: Times New Roman or Arial
- Notes: More conservative style. Heavier minimum font requirement. Black and white figures are common (color costs extra in print).

### NEJM (New England Journal of Medicine)
- Single column: 84 mm (992 px)
- Double column: 174 mm (2055 px)
- Minimum font: 8 pt (strict)
- Font: Helvetica
- Notes: Very clean, minimal style. Figures tend to be simple and high-contrast. Color is used sparingly.

### JCO (Journal of Clinical Oncology)
- Single column: 86 mm (1016 px)
- Double column: 178 mm (2102 px)
- Minimum font: 8 pt
- Font: Arial
- Notes: ASCO journal. Clinical trial figures should follow CONSORT diagram standards.

### Cancer Research / Clinical Cancer Research
- Single column: 85 mm (1004 px)
- Double column: 174 mm (2055 px)
- Minimum font: 6 pt
- Font: Arial or Helvetica

### BJU International / European Urology
- Single column: 84 mm (992 px)
- Double column: 174 mm (2055 px)
- Minimum font: 8 pt
- Font: Arial
- Notes: Relevant for Akira's urological cancer work.

### Default (no journal specified)
- Canvas: 800 × 600 px (landscape) or 600 × 800 px (portrait)
- Font: Arial
- Minimum font: 8 pt
- Panel labels: lowercase bold (**a**, **b**, **c**)
- Notes: Safe defaults that work for most journals. User can resize later.

## Applying a Template

When a user selects a journal:

1. Set the canvas width in `style.json` → `journal_template.width_px`
2. Set minimum font size → `journal_template.min_font_pt`
3. Set panel label format → `journal_template.panel_format` (e.g., "lowercase_bold" or "uppercase_parens")
4. Adjust element sizes proportionally — on a narrow single-column figure, reduce node widths and spacing by ~30%
5. Warn if any text in the JSON is below the minimum font size
6. Add the template info to the SVG as a comment: `<!-- Target: Nature, single column, 89mm -->`

## Important Caveat

Journal requirements change. These presets reflect 2024-2025 guidelines. Always tell the user to verify against the journal's current author guidelines before final submission. This skill handles the drafting phase — the user handles compliance.
