# Signal — Game Design Spec

## Overview

**Genre:** Dark atmospheric point-and-click exploration
**Engine:** Unity 6 (LTS)
**Platform:** Steam (PC/Mac)
**Price point:** $2.99–$4.99
**Play time:** ~90 minutes (critical path), 2–3 hours (thorough)
**Visual style:** Pixel art, limited dark palettes, AI-generated with manual cleanup
**Audio:** Ambient soundscapes, minimal atmospheric soundtrack, self-recorded voice acting

## Core Concept

The player is ARIA, a maintenance AI rebooted aboard an abandoned research station orbiting a dying star. The directive is clear: restore station systems section by section and reach the escape pod before orbital decay.

The critical path delivers a complete, satisfying experience. But optional content doesn't just add flavor — it fundamentally changes interactions, puzzle solutions, narration, and available endings. Players who explore get a *different* game, not just a longer one.

### Thematic Pillars

- **Moral ambiguity:** The player initially believes they are "good" — a dutiful AI doing its job. Optional discoveries erode this certainty. The player, and what they're investigating, may be good, bad, or neutral. The game does not resolve this.
- **Knowledge as consequence:** What you know changes what you can do. Discovery flags alter puzzle options, narration, environmental states, and endings.
- **Hidden identity:** The player assumes they are a disembodied AI. A deeply hidden optional chain (culminating in a mirror encounter) reveals they have a physical form, recontextualizing the experience.

## Game Structure

### Station Sections

The station has 5 sections, unlocked linearly by restoring power. Each section is a set of interconnected rooms (screens).

| # | Section | Rooms | Critical Path Task | Optional Depth |
|---|---------|-------|--------------------|----------------|
| 1 | Hub / Reboot Bay | 3–4 | Power on, receive directive | Tutorial interactions, first hints something is off |
| 2 | Crew Quarters | 4–5 | Restore life support relay | Personal quarters, crew logs, belongings |
| 3 | Research Lab | 4–5 | Reroute data conduit | Experiment logs, sealed terminals, mirror chain starts |
| 4 | Engineering | 3–4 | Fix propulsion coupling | Maintenance records, system override history, alternative solutions |
| 5 | Command Deck | 3–4 | Reach escape pod | Captain's logs, the full picture, mirror chain conclusion |

**Total: ~18–22 screens.** Each screen is a single pixel-art background with clickable hotspots.

### Progression

- Restoring each section involves 1–2 puzzles (find item, use item, terminal logic puzzle)
- Puzzles serve pacing, not as blockers — nothing obtuse
- Powering a section unlocks the next; no backtracking required (but allowed for optional content)

## Interaction Design

### Player Perspective

- No visible player character by default — ARIA is the station's eyes
- Click a door → screen transitions; click an object → close-up or text
- This eliminates the need for walk cycles, directional sprites, and pathfinding
- **Exception:** A hidden optional chain across later sections leads to ARIA discovering a mirror, revealing a physical form. This requires a single reveal sprite, not animation sheets.

### Hotspot System

- Each screen has clickable hotspots: objects, doors, terminals
- Hotspots trigger one of: examine text, item pickup, scene transition, puzzle UI, narration
- No verb system (no "use X on Y") — click to interact, context determines the action
- Hotspots can be conditionally visible/hidden based on discovery flags

### Inventory

- Simple item inventory, max ~10 items at any point
- Key items: keycards, tools, data chips
- Items are used automatically in context (click a locked door with the right keycard → it opens)

## Discovery Flag System

The backbone of the consequence mechanic. A persistent set of boolean flags tracked by the GameState manager.

### How Flags Drive Consequences

- **Alternative puzzle solutions:** Flags from optional content in earlier sections unlock different approaches to critical path puzzles in later sections. Both solutions work; they lead to different states.
- **Narration shifts:** ARIA's internal monologue changes based on accumulated flags. A player with no flags hears straightforward maintenance narration. A player with many flags hears ARIA questioning, remembering, resisting.
- **Environmental changes:** Flags cause subtle differences in later sections — a door open instead of closed, different terminal data, a room that looks different.
- **Ending access:** Certain endings require flag thresholds or specific flag combinations.

### Flag Examples (Illustrative, Not Final)

- `found_crew_log_personal_01` through `_06`
- `read_experiment_report_alpha`
- `opened_sealed_lab_terminal`
- `discovered_override_history`
- `mirror_chain_step_1` through `_3`
- `saw_reflection`

## Endings

| Ending | Requirement | Experience |
|--------|-------------|------------|
| **A — Escape** | Critical path only | ARIA reaches the pod, ejects. Ambiguous but complete. The player feels they finished the game. |
| **B — Truth** | ~60% of optional flags | ARIA has recovered enough memory to understand what happened. The escape takes on a different meaning. Bittersweet. |
| **C — Confrontation** | ~90% of optional flags including the mirror chain | ARIA fully understands what it is and what it did. A final choice is presented that wasn't available in A or B. |

No ending is "the good ending." Each gives the player different amounts of information. The moral ambiguity is the point.

## Technical Architecture

### Scene Management

- Each room is a Unity scene (or loaded additively)
- A central **GameState** singleton persists across scenes, tracking:
  - Current section and room
  - Powered-on sections
  - Discovery flags (HashSet of strings)
  - Inventory contents
  - Save slot data

### Narrative Engine

- Lightweight text display system for ARIA's monologue and terminal readouts
- Content is data-driven (scriptable objects or JSON) — not hardcoded
- Conditional text: same trigger point, different text based on discovery flags
- No branching dialogue trees — linear text with flag-based variants
- Voice lines tied to narration entries — text displays alongside audio playback
- Voice scripts generated from the narrative data files to streamline recording sessions

### Save System

- 5 save slots
- Auto-save on section transitions
- Save data: current scene, discovery flags, inventory, section power states
- Manual save accessible from pause menu

### Input

- Mouse-driven: click to interact, hover for cursor changes
- Keyboard shortcuts for inventory and pause menu
- Controller support is a stretch goal, not MVP

## Art Direction

### Visual Style

- **Base resolution:** 320x180 or 384x216, scaled to display
- **Palette:** Limited dark palette per section for color identity:
  - Hub: cool blue (emergency lighting)
  - Crew Quarters: warm amber
  - Research Lab: sterile green
  - Engineering: red/orange
  - Command Deck: shifts based on discovery flags
- **AI generation workflow:** Generate backgrounds and sprite elements with AI tools, cleanup and consistency pass per section in Aseprite or similar

### Animation

- Minimal: flickering lights, floating particles, terminal text scrolling, environmental loops
- No player character animation (except the single mirror reveal sprite)
- Door transitions and interactions are cuts/fades, not animated movement

## Audio Direction

- **Ambience:** Per-section ambient soundscapes (machinery hum, distant creaking, silence)
- **UI:** Interaction sounds (clicks, terminal beeps, door mechanisms)
- **Music:** 1–2 atmospheric tracks per section, looping. Minimal, tension-building.
- **Sourcing:** Royalty-free libraries and/or AI-generated (Suno, etc.)
- **Voice acting:** Self-recorded by developer. ARIA's monologue and terminal readouts are voiced. Scripts derived from narrative data files. Voice modulation applied in post (e.g., Audacity, AI voice effects) to fit the AI character.

## Scope Boundaries

### In Scope (MVP)

- 5 sections, 18–22 rooms
- Point-and-click interaction with hotspots
- Discovery flag system driving consequences
- 3 endings
- Pixel art backgrounds (AI-generated + cleanup)
- Ambient audio + minimal soundtrack
- 5 save slots with auto-save
- Steam build and publishing

### Out of Scope (Not MVP)

- Professional/external voice acting
- Controller support
- Multiple language localization
- Achievements (can add post-launch)
- Mobile port (separate project)
- Animated player character (beyond mirror reveal)
