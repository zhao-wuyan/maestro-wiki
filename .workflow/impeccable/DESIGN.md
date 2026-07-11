---
name: "Maestro Wiki"
description: "Flat functional design system for a Chinese-first Maestro command decision tool"
colors:
  primary: "#0D9488"
  on-primary: "#FFFFFF"
  secondary: "#14B8A6"
  accent: "#EA580C"
  background: "#F8FAFC"
  foreground: "#134E4A"
  muted: "#E8F1F4"
  border: "#B8D7D3"
  destructive: "#DC2626"
  ring: "#0F766E"
typography:
  display:
    fontFamily: "Inter"
    fontWeight: 700
    lineHeight: 1.2
  body:
    fontFamily: "Inter"
    fontWeight: 400
    lineHeight: 1.6
rounded:
  sm: "4px"
  md: "6px"
  lg: "8px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "#FFFFFF"
    rounded: "{rounded.md}"
    height: "40px"
    padding: "0 16px"
  card:
    backgroundColor: "#FFFFFF"
    rounded: "{rounded.lg}"
    padding: "16px"
  input:
    textColor: "{colors.foreground}"
    rounded: "{rounded.md}"
    height: "40px"
    padding: "0 12px"
---

## Overview

**Creative North Star: "The Decision Console"**

Maestro Wiki is a precise working instrument for choosing the next command. Its visual system keeps the interface quieter than the user's project: stable structure, compact information, explicit states, and evidence available on demand. The selected Flat Functional direction uses familiar controls and restrained surfaces so the decision itself remains central.

The product is not a marketing site or a conventional documentation portal. The first viewport exposes diagnosis, scenario access, and command search. Graphs are curated and finite, while a linear view provides the same information for mobile and accessibility.

**Key Characteristics:**

- Flat, bordered, and task-focused
- Teal for navigation, selection, graph continuity, and trust
- Orange for the chosen recommendation and decisive actions
- Inter for interface text, monospace only for commands and paths
- Evidence and uncertainty revealed progressively

## Colors

### Primary

- **Decision Teal** (`#0D9488`): current selection, verified progress, graph path, active navigation
- **On Primary** (`#FFFFFF`): text and icons on teal surfaces

### Secondary

- **Flow Teal** (`#14B8A6`): secondary graph continuity and supporting status

### Tertiary

- **Action Orange** (`#EA580C`): primary action and selected command recommendation

### Neutral

- **Application Background** (`#F8FAFC`): page background
- **Tinted Surface** (`#F0FDFA`): selected and explanatory surfaces used sparingly
- **Deep Teal Ink** (`#134E4A`): primary text
- **Quiet Surface** (`#E8F1F4`): muted controls and secondary bands
- **Structural Border** (`#B8D7D3`): dividers, nodes, cards, inputs

### Semantic

- **Destructive Red** (`#DC2626`): errors and destructive actions
- **Stale Amber** (`#B45309`): stale sources, translation drift, and conflicts
- **Focus Teal** (`#0F766E`): visible keyboard focus

Color MUST NOT be the only encoding for confidence, CLI support, freshness, or graph branch meaning.

## Typography

**Display Font:** Inter with system-ui fallback
**Body Font:** Inter with system-ui fallback
**Command Font:** JetBrains Mono or Cascadia Code with monospace fallback
**Character:** clear, trustworthy, restrained, functional

**Hierarchy:**

- **Page Title**: 700, `1.75rem`, 1.2
- **Section Heading**: 600, `1.25rem`, 1.3
- **Panel Heading**: 600, `1rem`, 1.4
- **Body**: 400, `1rem`, 1.6; prose limited to 65-75ch
- **Compact UI**: 400-500, `0.875rem`, 1.4
- **Label**: 500, `0.8125rem`, 1.35
- **Command**: 500, `0.875rem`, 1.4 in the command font

Font size MUST remain fixed by context and MUST NOT scale with viewport width. Letter spacing is `0`.

## Elevation

Flat by default. Borders, white surfaces, and muted full-width bands establish hierarchy. Resting command cards and graph nodes have no shadow.

- **Subtle** (`0 1px 2px rgba(15, 23, 42, 0.08)`): menus and raised transient controls
- **Medium** (`0 6px 18px rgba(15, 23, 42, 0.12)`): popovers and drawers
- **Elevated** (`0 12px 32px rgba(15, 23, 42, 0.16)`): dialogs only
- **Prominent**: not used

## Components

### Application Shell

- Stable navigation exposes Diagnosis, Scenarios, Commands, and Plaza.
- The usable decision experience appears immediately; there is no marketing hero.
- Page sections remain unframed. Cards are reserved for repeated commands and scenarios.

### Buttons

- **Shape:** 6px radius, stable 36-40px height
- **Primary:** Action Orange background with white text
- **Primary Hover:** darker color or opacity change without translation or scale
- **Secondary:** bordered neutral or teal treatment
- **Icon Buttons:** Lucide icons with tooltips and accessible names

### Command Cards

- White surface, 1px Structural Border, 8px radius, 16px padding
- Show command, short purpose, type/lifecycle, CLI support, and freshness
- Preserve equal dimensions in comparison mode
- Never nest cards inside cards

### Graph Nodes

- Stable width and constrained height
- Compact content shows command, CLI, complexity, and status
- Details and provenance open in a drawer
- Edges use short condition labels and non-color indicators

### Inputs

- 40px desktop height and 44px minimum touch target where appropriate
- 6px radius and 1px border
- Focus uses a visible teal ring of at least 2px effective width

### Drawers and Dialogs

- Drawers preserve diagnosis or graph context while showing details
- Dialogs are limited to confirmation, import validation, and destructive actions
- Dialog and drawer panels use at most 8px radius

## Do's and Don'ts

### Do

- Put diagnosis, scenario navigation, or command search in the first viewport
- Use Lucide icons for familiar actions
- Provide keyboard navigation, visible focus, and semantic labels
- Pair every color state with text or icon meaning
- Provide a linear equivalent for every scenario graph
- Preserve search/filter state across details and back navigation
- Use 150-200ms state transitions and respect reduced motion
- Test at 375px, 768px, 1024px, and 1440px without overlap

### Don't

- Do not build a marketing landing page or traditional docs tree
- Do not present an empty or unrestricted node canvas
- Do not use gradients, glass effects, decorative blobs, or ornamental shadows
- Do not create card walls or put cards inside cards
- Do not use oversized type inside tool surfaces
- Do not use monospace for all interface text
- Do not hide source freshness, CLI differences, or recommendation uncertainty
- Do not animate layout in ways that shift controls or obscure state
