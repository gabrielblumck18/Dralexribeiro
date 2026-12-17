---
name: relate-design-system
description: Apply the Relate visual design system when creating or changing interfaces, websites, components, or design tokens. Use this skill across projects whenever visual UI work is requested.
metadata:
  short-description: Apply the Relate design system
---

# Relate Design System

Apply this skill to visual interface work in every project. Treat the rules in [references/design-system.md](references/design-system.md) as the canonical specification. They are mandatory for visual decisions: inspect the reference before implementation, translate its tokens to the project's stack, and preserve its visual character across pages and components.

## Requirements

- Follow the reference for color, typography, spacing, shape, surfaces, elevation, layout, imagery, component patterns, and motion. Do not substitute a different visual language or invent extra brand colors.
- Reuse the exact values and CSS variable names when practical. If the project's framework needs another token format, map values faithfully and keep the mapping consistent.
- Build coherent responsive layouts while retaining the specified hierarchy, compact density, cool-white canvas, lavender washes, royal-blue emphasis, rounded geometry, and restrained motion.
- Treat component examples and the quick-start snippets in the reference as implementation guidance, not isolated samples: carry their rules into related components and states.
- The reference contains some extraction artifacts, omissions, and inconsistencies. Prefer explicit, repeated, semantically coherent rules and token definitions over malformed values. In particular, use valid token values from the color table/CSS quick start when prose examples contain truncated hex codes. Never reproduce invalid CSS values.
- Where a project requirement directly conflicts with a design rule, satisfy the functional requirement with the smallest visual deviation, retain the design system elsewhere, and make the conflict clear in the implementation summary. Do not silently redesign the system.

## Workflow

1. Inspect the target project's existing stack and UI conventions, then read the design reference.
2. Define or map design tokens before implementing visual elements; avoid one-off values when a token applies.
3. Implement the requested interface with the reference's component, layout, and motion patterns. Keep content and functionality appropriate to the project.
4. Review the resulting UI against the reference's Do's and Don'ts and all relevant component rules; correct visual mismatches before finishing.
5. When handing off, summarize the main design-system choices and any unavoidable deviations.
