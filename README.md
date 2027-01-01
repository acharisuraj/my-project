# AI UI/UX Design Analyzer

AI UI/UX Design Analyzer is an open-source project for reviewing interface screenshots and generating actionable design feedback.

Upload a design screenshot or UI capture to analyze:

- Accessibility
- Visual hierarchy
- Layout and spacing
- Design consistency
- Responsive behavior
- Content clarity
- General usability heuristics

## Why this project

Design reviews are often subjective and can be difficult for small teams to perform early. This project aims to provide a repeatable, low-cost first review that identifies likely usability, accessibility, and visual-design issues before a formal usability test or implementation begins.

The result is not a certification or a replacement for professional accessibility audits or real user testing. AI findings are suggestions that should be reviewed by a person.

## Planned analysis tools

### Input and image processing
- Screenshot loading for PNG, JPG, and WebP files
- Image preprocessing and cropping
- Viewport detection for desktop, tablet, and mobile layouts
- OCR for visible text
- Color and text-background pairing extraction
- Element and region detection
- Region splitting for headers, navigation, forms, content, dialogs, and footers

### Accessibility analyzer
- Text and component contrast checks
- Text-size and density review
- Mobile touch-target size review
- Visible labels and icon-only action review
- Color-only meaning detection
- Reading-order and content-clutter review
- Form, error, and navigation accessibility heuristics

Contrast values are calculated where image data is sufficient. Semantic issues use AI reasoning and require human confirmation.

### Layout and hierarchy analyzer
- Primary versus secondary action detection
- Heading and content hierarchy review
- Alignment and grid consistency
- Whitespace and density review
- Grouping and proximity analysis
- Scanning-path and above-the-fold review

### Visual consistency analyzer
- Color palette consistency
- Typography role consistency
- Component styling and state consistency
- Spacing rhythm and alignment
- Corner radius and shadow consistency
- Icon size and visual-style consistency

### Responsive-design analyzer
- Viewport-appropriate layout review
- Overflow and clipping detection
- Mobile navigation and stacking review
- Touch-target sizing
- Text line length and readable content width
- Fixed-width layout risk detection

Comparisons are strongest when the same screen is supplied at multiple viewport sizes.

### Content clarity analyzer
- Ambiguous or vague labels
- CTA specificity
- Jargon and technical language
- Placeholder-only labeling
- Error-message clarity
- Reading density
- Terminology consistency

### Usability heuristic analyzer
- Feedback and system status
- Error prevention
- Recognition over recall
- Undo and user control
- Empty states
- Cognitive load
- Consistency with common platform patterns

## Report format

Each finding will include:

- Category
- Severity: critical, high, medium, or low
- Confidence: high, medium, or low
- Screen region or approximate location
- Explanation of the issue
- Concrete remediation suggestion
- Export format: Markdown, JSON, CSV, or GitHub issue

Overlapping findings are deduplicated and prioritized by impact and confidence.

## MVP scope

The first milestone will support:

1. A screenshot or UI capture upload
2. Accessibility, hierarchy, consistency, responsive, content, and heuristic checks
3. Structured findings in Markdown and JSON
4. Multiple AI-provider adapters
5. A small sample library of screenshots and reports

Live DOM semantics, real keyboard testing, and true WCAG conformance testing cannot be determined from a screenshot alone. A browser or design-tool integration is a later milestone.

## Limitations

This project is image-first and AI-assisted. It may produce false positives and cannot verify:

- ARIA attributes or DOM semantics
- Keyboard navigation
- Screen-reader behavior
- Focus order
- Dynamic interaction states not shown in the uploaded image
- WCAG conformance
- Real usability with actual users

Results should be treated as early design-review findings, not final compliance decisions.

## Repository structure

```text
apps/
  api/          API and analysis orchestration
  web/          Screenshot upload and report interface
packages/
  core/         Shared types, pipeline, scoring, and errors
  analyzers/    Accessibility, hierarchy, consistency, and responsive rules
  prompts/      Versioned prompts for each analysis category
  workflows/    Screenshot, report, and prioritization workflows
  ai-providers/ Model adapters and provider interface
  image/        Preprocessing, OCR, region, and color utilities
  exporters/    Markdown, JSON, CSV, and GitHub issue exports
  schemas/      JSON schemas for findings and reports
docs/
  analysis-categories.md
  impact/
examples/
  screenshots/
  reports/
tests/
  unit/
  integration/
  e2e/
```

## Documentation

- [Analysis categories](docs/analysis-categories.md)
- [Project reach and impact](docs/impact/reach-and-impact.md)
- [Roadmap](ROADMAP.md)
- [Contributing](CONTRIBUTING.md)

## Project status

This project is at the initial repository and planning stage. The first implementation target is a usable screenshot analysis pipeline with sample reports and schema-validated output.