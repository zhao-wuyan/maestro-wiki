# Design System Master File

**Project:** Maestro Wiki
**Selected Variant:** A - Flat Functional
**Selected:** 2026-07-11
**Category:** Developer Productivity Tool

## Global Rules

### Color Palette

| Role | Hex | CSS Variable | Use |
|------|-----|--------------|-----|
| Primary | `#0D9488` | `--color-primary` | Current selection, graph progress, trusted state |
| On Primary | `#FFFFFF` | `--color-on-primary` | Text and icons on primary |
| Secondary | `#14B8A6` | `--color-secondary` | Secondary progress and supporting highlights |
| Accent/Action | `#EA580C` | `--color-accent` | Decisive actions and chosen recommendation |
| Background | `#F8FAFC` | `--color-background` | Application background |
| Surface Tint | `#F0FDFA` | `--color-surface-tint` | Selected or explanatory surfaces only |
| Foreground | `#134E4A` | `--color-foreground` | Primary text |
| Muted | `#E8F1F4` | `--color-muted` | Quiet controls and secondary surfaces |
| Muted Foreground | `#52656A` | `--color-muted-foreground` | Secondary text |
| Border | `#B8D7D3` | `--color-border` | Dividers, nodes, fields, panels |
| Destructive | `#DC2626` | `--color-destructive` | Errors and destructive actions |
| Warning | `#B45309` | `--color-warning` | Stale or conflicting evidence |
| Ring | `#0F766E` | `--color-ring` | Visible keyboard focus |

The interface MUST use neutral and white surfaces for most area. Teal MUST encode navigation, selection, graph continuity, and verified state. Orange MUST be reserved for a decisive command choice or primary action. Color MUST NOT be the only state encoding.

### Typography

- **UI and body:** Inter with `Segoe UI`, system-ui, sans-serif fallbacks.
- **Command and path text:** `JetBrains Mono`, `Cascadia Code`, monospace.
- **Scale:** fixed rem values; viewport-width font scaling MUST NOT be used.
- **Weights:** 400 body, 500 labels, 600 headings and buttons, 700 page titles only.
- **Letter spacing:** `0`.

### Spacing Variables

| Token | Value |
|-------|-------|
| `--space-1` | `4px` |
| `--space-2` | `8px` |
| `--space-3` | `12px` |
| `--space-4` | `16px` |
| `--space-5` | `20px` |
| `--space-6` | `24px` |
| `--space-8` | `32px` |
| `--space-10` | `40px` |

### Radius and Elevation

- Controls: `4px` or `6px`.
- Cards, graph nodes, panels, dialogs: maximum `8px`.
- Flat by default. Borders and surface contrast MUST define hierarchy.
- `0 1px 2px rgba(15, 23, 42, 0.08)` MAY be used for menus and raised transient controls.
- `0 12px 32px rgba(15, 23, 42, 0.16)` MAY be used for dialogs only.

## Component Specs

### Application Shell

- A stable top bar or side rail MUST expose Diagnosis, Scenarios, Commands, and Plaza.
- The first viewport MUST open the usable decision surface, not a marketing hero.
- Page sections MUST be unframed; cards are reserved for repeated commands and scenarios.

### Buttons

- Primary action: orange background, white text, 36-40px height, 6px radius.
- Selected mode and navigation: teal surface or teal text with an explicit icon/label.
- Icon buttons MUST use Lucide icons and accessible names.
- Hover and active states MUST NOT shift layout.

### Command Cards

- Cards MUST use white background, 1px border, and no resting shadow.
- Cards MUST expose command, short purpose, lifecycle/type, CLI support, and freshness.
- Comparison state MUST keep identical dimensions across cards.
- A card MUST NOT contain another card.

### Graph Nodes

- Nodes MUST have stable width and constrained height.
- The compact layer MUST show command, CLI, complexity, and status.
- Long rationale and provenance MUST open in a drawer or detail panel.
- Decision edges MUST have short text labels; color alone is insufficient.

### Inputs and Search

- Minimum input height: 40px desktop, 44px touch contexts.
- Focus MUST use a visible teal ring with at least 2px effective width.
- Search results MUST preserve query, filters, and navigation state.

### Drawers and Dialogs

- Use drawers for command detail and evidence without losing graph context.
- Use dialogs only for confirmation, import validation, or destructive actions.
- Nested framed panels MUST be avoided.

## Interaction and Motion

- Standard transitions: 150-200ms ease-out.
- Motion MUST communicate state, focus, expansion, or path selection.
- Page-load choreography and decorative animation MUST NOT be used.
- Reduced-motion mode MUST remove spatial movement while retaining state feedback.

## Responsive Rules

- Desktop graph view MAY be primary after diagnosis.
- Mobile MUST default to a linear step view and MAY offer an optional graph overview.
- Toolbars, filters, nodes, and counters MUST use stable responsive constraints.
- Chinese labels, English command names, and long CLI variants MUST not clip or overlap.

## Anti-Patterns

- Marketing landing composition, oversized hero typography, and CTA repetition.
- Traditional documentation trees as the primary navigation model.
- Unrestricted empty canvases or graphs without scenario bounds.
- Decorative card walls, gradients, glass effects, bokeh, or ornamental shadows.
- Monospace for all interface text.
- Hidden CLI differences, stale translations, or untraceable recommendations.
- Color-only graph edges, confidence, or validation states.

## Pre-Delivery Checklist

- [ ] Actual diagnosis or command-selection experience appears in the first viewport.
- [ ] Keyboard path covers diagnosis, graph/linear navigation, details, and search.
- [ ] Focus is visible and WCAG 2.2 AA contrast is verified.
- [ ] Reduced motion is supported.
- [ ] Desktop and mobile layouts have no text overlap or horizontal overflow.
- [ ] Graph nodes and comparison cards retain stable dimensions.
- [ ] Lucide icons are used for familiar actions; no emoji structural icons.
- [ ] No cards inside cards and no decorative section cards.
