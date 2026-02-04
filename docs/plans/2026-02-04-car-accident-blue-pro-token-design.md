# Car-Accident-Test Blue-Pro Token Adoption

Date: 2026-02-04

## Goal
Apply the Blue-Pro-type visual tokens (palette, typography, soft shadows) to Car-Accident-test while keeping all layouts, content, and step flow intact.

**Note:** This update includes a major UI visual overhaul (token-level re-skin across the entire interface).

## Design Decisions
- Typography: Use Inter + Noto Sans TC for the global sans stack; keep a system mono stack for numeric badges.
- Color system: Define `primary`, `background`, `surface`, `secondary`, `muted`, and `border` tokens and map existing stone/red classes to these tokens.
- Background: Use the warm `background` color globally and remove the dotted grid for a cleaner, Blue-Pro-style canvas.
- Surfaces: Replace pure white cards with `surface` to soften contrast, and align borders to the `border` token.
- Emphasis: Replace red accents with `primary` amber, using subtle `primary/10` fills for status chips.
- Shadows: Add soft shadow tokens (`shadow-soft`, `shadow-soft-xl`) to match the gentler Blue-Pro visual weight.

## Out of Scope
- No component restructuring or layout changes.
- No content edits or flow changes.
