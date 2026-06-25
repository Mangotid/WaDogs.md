# Design System Inspired by Watch Dogs 2 (DedSec)

> Category: Themed & Unique
> Vibrant hacktivist-collective interface: street-art energy, glitch accents, and bold one-tap actions for a playful, open Bay Area network.

## 1. Visual Theme & Atmosphere

A DedSec hacktivist console with San Francisco street energy. Where ctOS is cold corporate surveillance, this is the counterculture answer: bright, irreverent, sticker-and-spray-paint maker culture turned against the system. Daylight surfaces, saturated neon, glitch art, and the DedSec skull. The interface feels human, playful, and rebellious — tech as protest, not control.

- Visual style: vibrant, urban, glitch-pop, hacktivist
- Color stance: light base with bold high-saturation neon accents
- Design intent: Keep outputs recognizable to the DedSec / street-art style family while preserving usability, contrast, and readability.

## 2. Color

- Primary: #FF0066 — DedSec magenta. Primary CTAs, brand marks, the spray-paint signal.
- Secondary: #00E0C6 — Electric teal for links, secondary emphasis, and selection.
- Accent: #C724FF — Glitch violet for highlights, decals, and interactive flourishes.
- Success: #7CFF00 — Hacktivist lime. Operation complete, network breached, all clear.
- Warning: #FFC400 — Caution yellow. Detection rising, partial progress.
- Danger: #FF2D2D — Alert red. Failed op, hostile detection, destructive actions.
- Surface: #F4F4F2 — Bright off-white concrete base for large backgrounds and cards.
- Ink: #0E0E10 — Near-black spray ink for body copy and high-contrast type.
- Elevated: #FFFFFF — Pure white for raised cards and panels above the base.
- Muted: #6E6E78 — Concrete gray for metadata, captions, and secondary labels.

- Favor Primary (#FF0066) as the lead brand and action signal; pair sparingly with Accent (#C724FF) and Secondary (#00E0C6).
- Use Surface (#F4F4F2) and Elevated (#FFFFFF) for clean, daylight composition; let neon do the shouting.
- Keep body copy on Ink (#0E0E10); reserve Muted (#6E6E78) for supporting metadata only.
- A dark variant is allowed (swap Surface→#0E0E10, Ink→#F4F4F2) for "night op" screens — neon accents stay identical.
- Status colors (lime/yellow/red) are reserved for system states — never decorative.

## 3. Typography

- Scale: 12/14/16/20/28/40/56
- Families: primary=Inter, display=Archivo Black, mono=Space Mono
- Weights: 400, 500, 600, 700, 900
- Display (Archivo Black) carries the bold street-poster personality — heavy, uppercase, sticker-like.
- Body text (Inter) optimizes scanability and contrast on bright surfaces.
- Use mono (Space Mono) for data readouts, IDs, hashes, coordinates, and code — the "machine voice".
- Glitch/offset and halftone treatments are reserved for display headlines, never body copy.

## 4. Spacing & Grid

- Spacing scale: 8pt baseline grid (4pt allowed for dense readouts and chips)
- Keep vertical rhythm consistent, but compositions can feel layered like a poster wall.
- Align core modules to a predictable grid; controlled overlap and angled stickers are allowed as accents.
- Whitespace stays generous so saturated neon never overwhelms the layout.

## 5. Layout & Composition

- Frame content in bold cards: heavy headline → support text → primary action.
- Keep hierarchy loud and obvious; the lead action should read from across the room.
- Use whitespace and color blocks to separate concerns before adding borders.
- Sticker/decal motifs, tape, and the DedSec skull are acceptable accents — use them sparingly and intentionally.

## 6. Components

- Buttons: primary action uses Primary (#FF0066) with a crisp active press; secondary actions stay neutral (Elevated fill, Ink text, subtle border).
- Inputs: light fields with a Primary focus-visible ring, clear labels, mono values where data is machine-like, explicit Danger (#FF2D2D) error states.
- Cards / panels: consistent radii, generous padding, Elevated background, and bold color-block headers over heavy shadows.
- Status badges: bright pill chips using Success / Warning / Danger to mirror operation states.
- Tags / stickers: neon chips with strong fills for categories and labels — keep contrast accessible.

## 7. Motion & Interaction

- Use Primary (#FF0066) as the interaction signal — fast spray-on reveals, focus rings, and progress.
- Default to short, snappy transitions (150–250ms) with energetic easing; a single glitch/RGB-split accent is allowed on reveal, never on repeat.
- Make hover, focus-visible, active, disabled, and loading states explicit and distinct.
- Loading reads as a "hack in progress" (linear progress, scrambling text) rather than a generic spinner.

## 8. Voice & Brand

- Tone: playful, irreverent, confident — hacktivist with a grin. "Hack the planet", "We're in", "System owned".
- Keep microcopy action-oriented and human; the brand has attitude but UI labels stay literal and clear.
- Preserve the DedSec identity in headlines and section labels while keeping controls unambiguous.

## 9. Anti-patterns

- Do not introduce off-palette colors when an existing token solves the problem.
- Do not let multiple neons fight at once — Primary leads, others support.
- Do not over-glitch: RGB-split and scramble effects must never reduce readability or trigger discomfort.
- Do not flatten hierarchy by using one type size/weight for everything.
- Do not mix unrelated visual metaphors (no cold corporate-console UI inside the DedSec world).
- Do not use status colors decoratively — lime/yellow/red always mean something.
