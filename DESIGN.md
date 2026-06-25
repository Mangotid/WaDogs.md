# Design System Inspired by Watch Dogs (ctOS)

> Category: Themed & Unique
> Surveillance-grade hacker interface: live data overlays, HUD framing, and decisive single-action controls for an open, connected city.

## 1. Visual Theme & Atmosphere

A ctOS-style operator console. The city is a network and the user is the operator: dark surfaces, scanning overlays, profile cards, and signal-driven accents. Information feels intercepted in real time — present it with restraint, clarity, and the cold confidence of a system that already knows.

- Visual style: dark, technical, cyber-surveillance
- Color stance: deep neutral base with high-signal accents
- Design intent: Keep outputs recognizable to the ctOS / hacker-HUD style family while preserving usability, contrast, and readability.

## 2. Color

- Primary: #00E5FF — ctOS signal cyan. Use for active state, scan lines, and primary CTAs.
- Secondary: #0A84FF — Deep network blue for links, secondary emphasis, and selection.
- Success: #39FF14 — Access-granted green. Connection established, profile cleared.
- Warning: #FFB000 — Amber alert. Trace in progress, partial signal, caution.
- Danger: #FF0033 — Access-denied / hostile red. Failed hacks, threats, destructive actions.
- Surface: #0B0F14 — Near-black console base for large backgrounds.
- Elevated: #131A22 — Raised cards, panels, and HUD modules above the base surface.
- Text: #E6F1FF — Cool off-white for body copy on dark surfaces.
- Muted: #6B7A8D — Slate gray for metadata, timestamps, and secondary labels.
- Grid line: #1E2A36 — Hairline borders, dividers, and the background scan grid.

- Favor Primary (#00E5FF) as the single interaction signal; do not dilute it across passive elements.
- Use Surface (#0B0F14) and Elevated (#131A22) to build depth instead of heavy shadows.
- Keep body copy on Text (#E6F1FF); reserve Muted (#6B7A8D) for supporting metadata only.
- Status colors (green/amber/red) are reserved for system states — never decorative.

## 3. Typography

- Scale: 12/14/16/20/28/40/56
- Families: primary=Rajdhani, display=Orbitron, mono=JetBrains Mono
- Weights: 300, 400, 500, 600, 700
- Display and headings carry the techno-surveillance personality (condensed, geometric, uppercase-friendly).
- Body text optimizes scanability and high contrast on dark surfaces.
- Use mono (JetBrains Mono) for data readouts, IDs, coordinates, timestamps, and code — anything "machine-emitted".

## 4. Spacing & Grid

- Spacing scale: 8pt baseline grid (4pt allowed for dense HUD readouts)
- Keep a strict vertical rhythm; the interface should feel engineered, not arranged.
- Align modules to a predictable grid so panels read like instruments on a console.
- A subtle background grid (Grid line #1E2A36) may reinforce the "map / data plane" metaphor — keep it low-contrast.

## 5. Layout & Composition

- Frame content in HUD-style panels: header label → live data → primary action.
- Keep hierarchy unmistakable; the operator should never hunt for the next move.
- Use whitespace and hairline grid lines (#1E2A36) to separate concerns before adding fills or glows.
- Corner ticks, thin brackets, and label chips are acceptable framing devices — use them sparingly and consistently.

## 6. Components

- Buttons: primary action uses Primary (#00E5FF) with a faint glow on hover; secondary actions stay neutral (Elevated fill, Muted text).
- Inputs: dark fields with a Primary focus-visible ring, monospace values where data is machine-like, and explicit Danger (#FF0033) error states.
- Cards / panels: consistent radii, 1px Grid-line borders, Elevated background, and a restrained elevation strategy.
- Status badges: pill chips using Success / Warning / Danger to mirror connection and trace states.
- Data readouts: monospace, right-aligned numerics, Muted labels above bright values.

## 7. Motion & Interaction

- Use Primary (#00E5FF) as the interaction signal — scan-line sweeps, focus rings, and progress.
- Default to short, purposeful transitions (150–250ms) with stable easing; a single glitch/flicker accent is allowed on reveal, never on repeat.
- Make hover, focus-visible, active, disabled, and loading states explicit and distinct.
- Loading reads as a "scan" or "trace" (linear progress, ticking readout) rather than a generic spinner.

## 8. Voice & Brand

- Tone: terse, technical, operator-grade — "Access granted", "Trace complete", "Profile updated".
- Keep microcopy action-oriented and literal; the system reports facts, it does not chat.
- Preserve the ctOS identity in headlines and section labels while keeping UI labels unambiguous.

## 9. Anti-patterns

- Do not introduce off-palette colors when an existing token solves the problem.
- Do not spread Primary cyan across passive elements — it must stay the signal of action and state.
- Do not over-glitch: flicker and scan effects must never reduce readability or trigger discomfort.
- Do not flatten hierarchy by using one type size/weight for everything.
- Do not mix unrelated visual metaphors (no soft/organic UI inside the console).
- Do not use status colors decoratively — green/amber/red always mean something.
