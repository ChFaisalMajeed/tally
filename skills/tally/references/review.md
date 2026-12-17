# Review

Start with the primary task using ordinary content. Repeat with one realistic failure. Prioritize blocked tasks and data loss, then exclusion or confusion, then finish.

| Probe | Look for | Repair |
| --- | --- | --- |
| Keyboard only | Invisible focus, traps, missing actions | Native semantics, logical order, restored focus |
| Narrow screen and zoom | Clipped totals, hidden actions | Reflow, wrap or disclose secondary fields |
| Doubled labels and RTL | Broken alignment or meaning | Logical properties, localized formatting, correct direction |
| Empty, zero, missing, very large | Misleading equivalence or overflow | Explicit states and full-value access |
| Slow response and rapid retry | Duplicate writes, stale results | Guard submission and ignore superseded reads |
| Touch and reduced motion | Hover-only data or disorienting movement | Explicit controls and immediate state changes |
| Image or font unavailable | Lost meaning or layout shift | Useful alternatives, reserved dimensions, fallback metrics |

Aim for 4.5:1 contrast for normal text, 3:1 for large text and meaningful control boundaries. Check actual combinations including focus, overlays and alternate themes. Use non-color cues. Prefer 44px touch targets. Check layout around 320, 375, 768 and 1280 CSS pixels when relevant, plus the exact width where the layout changes.

Keep stress fixtures out of production. Review the final rendered result where available. Distinguish source inspection, emulation and physical-device observations. Report a finding with its location, reproduction, user impact and remedy. State any unchecked condition. A checklist alone cannot establish accessibility conformance.
