# Analysis Categories

The analyzer combines AI vision reasoning with deterministic image measurements and rule-based checks. Because the input is a screenshot rather than live DOM or browser code, the confidence level is shown with every finding.

## 1. Input and preprocessing

| Tool | Purpose |
| --- | --- |
| Screenshot loader | Accept PNG, JPG, and WebP UI captures |
| Image preprocessor | Normalize, resize, denoise, and crop inputs |
| Viewport detector | Identify desktop, tablet, or mobile layouts |
| OCR | Extract visible text and labels |
| Color extractor | Identify palettes and text-background pairs |
| Element detector | Identify buttons, inputs, cards, navigation, headings, and icons |
| Region splitter | Separate headers, sidebars, content, forms, modals, and footers |

## 2. Accessibility analyzer

Checks for:

- Text and component contrast
- Small or densely packed text
- Touch targets that are too small or too close
- Icon-only actions
- Placeholder-only form labels
- Errors communicated only by color
- Missing or unclear visible labels
- Reading-order and content-clutter risks

Deterministic contrast calculations are used when sufficient pixel data is available. Semantic findings are AI-assisted and assigned confidence scores.

## 3. Layout and hierarchy analyzer

Checks for:

- Competing primary actions
- Weak heading and section hierarchy
- Alignment and grid inconsistencies
- Crowded or excessively sparse regions
- Poor grouping or visual proximity
- Unclear scanning paths
- Weak above-the-fold priorities
- Visual-density problems

## 4. Visual consistency analyzer

Checks for:

- Inconsistent typography roles
- Conflicting button, input, card, and state styles
- Unrelated or excessive colors
- Spacing rhythm drift
- Mixed corner radii or shadow styles
- Mixed icon sizes or visual styles
- Alignment patterns that should share an edge

## 5. Responsive-design analyzer

Checks for:

- Overflow and clipped content
- Fixed-width layouts
- Unusable mobile stacking
- Desktop navigation presented on small viewports
- Excessive or insufficient spacing
- Touch targets that are too small
- Text that is too narrow or too wide

Multiple screenshots of the same screen at different viewport sizes provide the strongest responsive comparison.

## 6. Content clarity analyzer

Checks for:

- Ambiguous CTA and link labels
- Vague form instructions
- Unclear error messages
- Technical jargon
- Placeholder-only labels
- Excessive reading density
- Inconsistent terminology

## 7. Usability heuristic analyzer

Checks for:

- Missing feedback or system status
- Risky actions without confirmation
- Excessive reliance on memory
- Missing undo or exit options
- Unclear empty states
- Cognitive overload
- Deviations from common interface conventions

## 8. Prioritization engine

The prioritization engine:

- Assigns severity and confidence
- Scores findings by impact and likely remediation effort
- Deduplicates overlapping findings
- Groups findings by category and screen region
- Produces a prioritized top-level summary

## 9. Report and export tools

Every finding will use a consistent structured format and can be exported as:

- Markdown for human review
- JSON for integrations
- CSV for tracking
- GitHub issues for implementation work
- Annotated images in a later milestone

## Known limitations

Screenshot analysis cannot verify:

- DOM semantics
- ARIA attributes
- Keyboard navigation
- Real focus order
- Screen-reader behavior
- Dynamically generated focus or hover states
- WCAG conformance
- Effectiveness with actual users

All findings should be reviewed by a designer or developer and validated through testing.
