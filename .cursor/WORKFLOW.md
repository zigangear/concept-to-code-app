# Visual Concept Lab — Master Workflow
*Synced with Concept to Code · Complete Field Guide · 2026*

From brief to shipped prototype. Eight stages — five in Claude, three in Cursor.
Every stage has a defined input, output, and skill. No stage is skipped.

---

## Stage Map

| Stage | Where | Skills | Output |
|---|---|---|---|
| 01 · Brief Extraction + Category Audit | Claude | `extractor` · `semiotic-codes` (category audit) | Structured brief + Exclusion Zone |
| 02 · Framework Selection + Concept Method | Claude | `framework-mapper` → one of: `ghosty-collider` · `semiotic-codes` · `concept-generator` | Framework output (Ghost / Codes / Threat / Blended Space) |
| 03 · Concept Generation + Selection | Claude | `concept-generator` (path-matched) · `critic` (NFRT) | 3–5 concepts → 1 selected + amplified |
| 04 · Visual Language + Reference Analysis | Claude | `reference-analyst` · `visual-tension` · `typography-selector` · `color-fundamentals` | Visual system: type + color + pacing |
| 05 · Creative Direction Document | Claude | Synthesis of all prior | `creative-direction-document.md` |
| 05.5 · HTML Concept Proof + Style Reference | Claude | — (executes CDD variables directly) | Rendered HTML: Style Reference + 1–2 concept sections |
| ── HANDOFF ── | Claude → Cursor | CDD validated. Concept proof passed. | — |
| 06 · Page Architecture | Cursor | `story-architecture.mdc` | HTML skeleton + CSS variable system |
| 07 · Visual Execution | Cursor | `story-architecture.mdc` · `critic.mdc` (on standby) | Complete prototype, section by section |
| 08 · Critic Gate — QA Review | Both | `critic.mdc` (Cursor) · `critic.md` (Claude) | Fixes list + Protected items |

---

## STAGE 01 — Brief Extraction + Category Audit

**Skills:** `extractor` · `semiotic-codes`
**Time:** 20 min
**Input:** any source — brief, product description, strategy notes, founder memo
**Output:** structured brief + Category Audit

### Brief must contain before moving to Stage 02:
- **Core Transformation** — format: "Before: [state]. After: [state]. Product is the mechanism."
- **Internal Problem** — must be an emotion, not a feature request
- **Target Audience psychographics** — what they fear losing + what they aspire to become
- **Exclusion Zone** — written as a directive: "This project will never use..."
- **Whitespace Opportunity** — unclaimed emotional territory in the category
- Zero unresolved [UNKNOWN] fields in the three critical areas above

### Category Audit output:
```
DOMINANT CODES: what everyone uses (visual / verbal / structural)
RESIDUAL CODES: conventions that are aging
EMERGENT CODES: unclaimed territory from outside the category
EXCLUSION ZONE: specific directive — "This project will never use: [...]"
WHITESPACE OPPORTUNITY: emotional territory no competitor owns
```

---

## STAGE 02 — Framework Selection + Concept Method

**Skills:** `framework-mapper` → then the selected framework
**Time:** 30 min
**Input:** completed brief + Exclusion Zone + Core Transformation + Category Audit

### Decision Logic — run framework-mapper first, then follow the match:

| If the brief is... | Use this framework |
|---|---|
| Category visually saturated — any obvious direction looks like a competitor | **GHOSTY COLLIDER** → Fragment Harvest → Ghost Extraction → Collision Matrix → Vision Crystallization → Reality Bridge |
| Brand positioning / identity work — need to understand what the category already says | **SEMIOTIC ENGINEERING** → Brand Deconstruction → Code Identification → Cultural Scoping → Gap Elimination |
| B2B / complex product — audience justifies decisions to others | **STORYKERNEL** → Existential Threat → Mentor → Talisman → New Potential |
| Premium / portfolio / returnable audience — depth matters more than conversion speed | **LAYERED METAPHOR** → Blended Space → First / Second / Deep Read |
| Brief is ambiguous OR two paths score equally | **Run both, compare at Stage 03** |

### Checkpoint before Stage 03:
- Framework selected with documented reason (not "it usually works")
- Ghosty Collider: Ghost passes self-test (can't identify industry) + 2 Electric Collisions
- Semiotic Engineering: Dominant / Residual / Emergent codes + Gap + Smashable Asset
- StoryKernel: Existential Threat (verifiable external shift) + Mentor role + Talisman
- Layered Metaphor: Blended Space + three read levels roughed out

---

## STAGE 03 — Concept Generation + Selection

**Skills:** `concept-generator` (path-matched to Stage 02 framework) · `critic` (NFRT check)
**Time:** 30 min
**Input:** Stage 02 framework output + brief throughout

### Use the concept-generator prompt that matches Stage 02:
- Ghosty Collider path → Ghost + Collision → concept output
- Semiotic Engineering path → Emergent Codes + Gap → concept output
- StoryKernel path → Existential Threat + Talisman → concept output
- Layered Metaphor path → Blended Space → concept output

### Per concept output format:
```
CONCEPT [N]: [title]
LOGLINE: [one sentence — no marketing language]
CORE TENSION: [the contradiction that gives this energy]
EMOTIONAL PROMISE: [one word]
VISUAL METAPHOR: [what the camera sees — not an adjective]
WHY NOW: [cultural / market reason]
3-LEVEL PROBLEM: External / Internal / Philosophical
NFRT: N[·] F[·] R[·] T[·]
RISK: [what could fail]
```

### Selection + Amplification:
Select where Resonance and Timeliness are both strongest.
Amplify 30–40%. Remove all hedges. Document "What We Are Refusing."

### Checkpoint before Stage 04:
- 3–5 concepts, each in a genuinely different emotional register
- One selected concept with amplified logline + tension + visual metaphor
- "What We Are Refusing" explicitly named
- Internal and Philosophical problem levels addressed (not just External)

---

## STAGE 04 — Visual Language + Reference Analysis

**Skills:** `reference-analyst` · `visual-tension` · `typography-selector` · `color-fundamentals`
**Time:** 40 min
**Input:** selected + amplified concept · Visual Metaphor · Emotional Promise · Core Tension

### Four skill runs — in this order:

**1. `reference-analyst`** — 3–5 references from outside the product category
Extract transferable principles, not surface features. Per reference:
```
FORMAL SIGNATURES: typography / color / grid / pacing / motion / imagery
WHAT WORKS: [3 elements + mechanical reason each]
TRANSFERABLE PRINCIPLES: the rules behind the choices
HOW TO TRANSFER WITHOUT COPYING:
CULTURAL CONTEXT:
```
After 3+ references: Pattern Recognition → Emergent Direction → Gap → Vocabulary to Adopt / Avoid

**2. `visual-tension`** — pacing arc + cinematic technique + atmosphere
```
ATMOSPHERE PROFILE: [tension / precision / discovery / warmth / disruption]
PACING ARC: Exposition / Rising Action / Climax / Falling Action / Resolution
TENSION TECHNIQUE: [Dutch Angle / Shallow DoF / Low Angle / Leading Lines / Stillness]
SIGNAL STRUCTURE: First Read / Second Read / Deep Read
COLOR ARC: palette per narrative state
HAPPY MISTAKE POTENTIAL:
```

**3. `typography-selector`** — character before font name
Step 1: Define character (role, weight contrast, historical signal, prohibition)
Step 2: Propose 2–3 directions (headline + body + mono/accent + pairing logic)

**4. `color-fundamentals`** — 3 palette directions based on Emotional Promise
```
SEMANTIC LAYER: Primary 60% / Secondary 30% / Accent 10%
NARRATIVE LAYER: --color-exposition / --color-rising / --color-climax / --color-resolution
USAGE RULES: [when accent appears + primary prohibitions]
```

### Checkpoint before Stage 05:
- References analysed with transferable principles (not surface features)
- Pacing arc defined across all 5 Freytag acts
- Cinematic tension technique selected and medium-translated
- Typographic character defined before any font name committed
- Color system: semantic layer + narrative layer complete
- Reality Bridge: one non-removable element named

---

## STAGE 05 — Creative Direction Document

**Skills:** synthesis of all prior
**Time:** 35 min
**Input:** all Stage 01–04 outputs
**Output:** `creative-direction-document.md` — save to project root, paste into Cursor chat

### CDD structure (adaptive — fill the Conceptual Foundation section matching Stage 02 framework):

```
CREATIVE DIRECTION DOCUMENT
Project: [name] · Framework path: [name] · Date: [date]

CORE IDEA
[One sentence. Specific image. No competitor could claim this.]

NARRATIVE SPINE
Framework: / Arc: / Scroll structure:

KEY MESSAGES — max 3, in narrative order

CONCEPTUAL FOUNDATION [fill only the matching framework field]
Ghosty Collider → Ghost + Cinematic Image
Semiotic Engineering → Emergent Code Territory + Smashable Asset
StoryKernel → Existential Threat + Talisman
Layered Metaphor → Blended Space + First / Second / Deep Read

VISUAL PRINCIPLES — 5–7 rules that make decisions (not describe qualities)

TYPOGRAPHIC SYSTEM
Headline: [font + weights] — Role:
Body: [font + weight] — Role:
Accent/Mono: [font] — Role:
Scale: Display / Headline / Subhead / Body / Caption

COLOR SYSTEM
Primary [hex] / Secondary [hex] / Accent [hex — appears only when: condition]
--color-exposition / --color-rising / --color-climax / --color-resolution

SCENE BREAKDOWN — every section, no gaps, no TBDs
Per section: name · narrative function · visible elements · user emotion · color state · motion trigger

CORE TENSION TO PROTECT
[The one thing that cannot be removed regardless of scope, time, or feedback pressure.]

QUALITY CRITERIA — specific and testable
```

### Checkpoint before crossing the handoff:
- Core Idea in one sentence no competitor could claim
- Conceptual Foundation section filled for the framework actually used
- Scene Breakdown complete — every section described, no TBDs
- Core Tension to Protect named as one specific, irreducible thing
- Quality Criteria are testable — not descriptive
- File saved as `creative-direction-document.md` in project root

---

## STAGE 05.5 — HTML Concept Proof + Style Reference

**Skills:** none (executes CDD variables directly — no skill invocation needed)
**Time:** 20 min
**Input:** `creative-direction-document.md` — specifically the CSS variable block, Typographic System, Color System, Scene Breakdown
**Output:** single HTML artifact — two deliverables in one file
**Optional but recommended** — skip only if the CDD is a direct iteration of an already-proven visual system

### Why Claude, not another tool:
Claude receives the CSS variables verbatim and executes them. Tools like Figma Make or Google Stitch interpret your description in their own visual language. Stage 05.5 renders *your* system, not an interpretation of it.

### Two deliverables:

**Deliverable A — Style Reference (always)**
- Typography scale: Display → Caption, each with semantic role label
- Colour palette: semantic layer swatches + narrative layer swatches with hex and role
- Base components with interactive states: button (default/hover/pressed/disabled), input (empty/focused/filled), card
- All values from CSS variables — zero hardcoded hex or font-family

**Deliverable B — Concept Sections (section count by project type)**

| Project type | Sections to render |
|---|---|
| Any | Hero (mandatory) |
| E-commerce | Hero + Product Listing Page or Product Detail Page |
| B2B / SaaS / Complex product | Hero + USP Featured section |
| Editorial / Content platform | Hero + Blog Post layout |
| Brand / Campaign / Portfolio | Hero only |

### 3-second test (must pass before crossing to Cursor):
Close eyes. Open for 3 seconds. Close again.
- Is the Core Tension felt before any text is read? 
- Is one element dominant — or are three competing?
- Does the colour state match the named narrative stage?

If any answer is no → return to Stage 05, identify the underspecified CDD field, correct it.

### Checkpoint before HANDOFF:
- Style Reference renders all CSS variables correctly — no fallbacks visible
- Typography scale communicates weight contrast from the CDD character definition
- Narrative layer colours feel meaningfully different (not same palette at different brightness)
- Hero section passes the 3-second test
- No check failed — if one did, CDD was corrected before proceeding

---

## ── HANDOFF ──

**The concept is now locked. Visual system validated. Claude → Cursor.**

Everything before this line was open exploration.
Everything after is closed execution — the CDD is the only authority.
Stage 05.5 has confirmed the visual system renders as designed.
If Stage 05.5 failed any checkpoint, it was corrected before this line.

Paste CDD in full as the first message in Cursor chat.
Open `creative-direction-document.md` as a file in the Cursor project.

---

## STAGE 06 — Page Architecture

**Skills active:** `story-architecture.mdc` (always active on .html files)
**Time:** 30 min
**Input:** `creative-direction-document.md` — open as file AND pasted as first message

### What gets built:
1. HTML skeleton — sections in exact Scene Breakdown order, IDs matching narrative stage names (never `#hero`, `#features`, `#cta`)
2. CSS custom properties — copied exactly from CDD:
   `--color-exposition` · `--color-rising` · `--color-climax` · `--color-resolution`
   plus `--color-primary` · `--color-secondary` · `--color-accent`
3. CSS font variables — from CDD Typography System:
   `--font-headline` · `--font-body` · `--font-accent`
4. Typography scale — `--scale-display` / `--scale-headline` / `--scale-subhead` / `--scale-body` / `--scale-caption`
5. Scroll architecture — placeholder comments per section: what animates, at what scroll depth, what it communicates

### Checkpoint before Stage 07:
- Section IDs match Scene Breakdown names exactly — verified against CDD
- All CSS variables set — semantic layer + narrative layer both present
- No hardcoded hex values or font families
- Section order matches Narrative Spine exactly

---

## STAGE 07 — Visual Execution — Section by Section

**Skills active:** `story-architecture.mdc` · `critic.mdc` (on standby)
**Time:** 60–90 min
**Rule:** one section → review in browser → approve → next section. Never batch-build.

### Per section: use the Section Build prompt from the CDD Scene Breakdown.

### Image generation — four tools, use the one you control best:

**ChatGPT Image / GPT-4o** — natural language, one prompt block
**Flux / NanoBanana / Ideogram / Leonardo** — positive + negative prompt + seed
**Krea.ai node workflow** — seed lock + style reference node for cross-section consistency
**Midjourney** — `--style raw --v 6.1 --seed [fix seed]`

For all image tools — run the Visual Brief prompt first:
```
SUBJECT / LIGHTING / MATERIAL QUALITY / COMPOSITION / ATMOSPHERE
COLOR TEMPERATURE / WHAT IS NOT IN THIS IMAGE / ASPECT RATIO
```
Describe the metaphor, not the product. Fix seed across all section images for visual consistency.

### Checkpoint before Stage 08:
- Every Scene Breakdown section built and reviewed in browser
- Each section passes anti-generic check
- All CSS references use variables — no hardcoded values
- Key visuals generated with consistent seed / style reference
- CDD Core Tension to Protect is visible in the prototype — you can point to it

---

## STAGE 08 — Critic Gate — QA Review

**Skills:** `critic.mdc` (Cursor) · `critic.md` (Claude — strategic review)
**Time:** 30 min
**Input:** full prototype + `creative-direction-document.md` as comparison document

### Step 1 — Strategic Review in Claude (before Cursor QA)

Run against the CDD. Five questions — each requires specific yes/no + evidence:
1. **Concept Survival:** Is the Stage 02 conceptual foundation traceable in the prototype?
2. **Core Tension:** Is the Core Tension to Protect visible without explanation?
3. **Emotional Promise:** Does the prototype produce the stated Emotional Promise in 3 seconds?
4. **What We Are Refusing:** Does the prototype accidentally do the thing we refused?
5. **Narrative Arc:** Does the scroll feel like a story — or a list of sections?

### Step 2 — Cursor QA

Say: "Run full critic checklist on index.html against the CDD."

### Protected List — before any fixes:
Name at least 3 things that are working and must not change. The critic will not touch these.

### Reactive Scenarios:

| Scenario | Condition | Action |
|---|---|---|
| A | Execution generic, concept intact | Anti-genericity protocol — re-run Section Build with Exclusion Zone explicit |
| B | Concept eroded, execution technically correct | Concept Drift Check — find origin section, fix that decision first |
| C | Typography broke away from CDD system | Typography audit — list all non-variable font declarations, replace |
| D | Visual system inconsistent across sections | System consistency sweep — audit all hardcoded hex values, replace |

### Final checkpoint:
- Hook works in under 3 seconds without reading text
- One dominant visual element on the first screen
- Narrative arc is felt through the scroll — tension builds, releases, resolves
- Conceptual foundation from Stage 02 traceable from CDD to live page
- Live URL on Vercel — tested on mobile

---

## .cursor/rules — Active Skills

| File | Trigger | Function |
|---|---|---|
| `story-architecture.mdc` | Always active on .html / .css / .jsx | Enforces section naming, Freytag pacing, CSS variable discipline, anti-genericity, motion as narrative |
| `critic.mdc` | Manual — "Run critic on [file]" | QA gate: concept survival, core tension, visual system audit, reactive scenarios |
| `ghosty-collider.mdc` | Manual — when brief needs category-breaking | Ghosty Collider 5-step protocol in Cursor context |
| `semiotic-codes.mdc` | Manual — when positioning / identity work | Semiotic Engineering in Cursor context |
| `html-prototypes.mdc` | Active on .html | HTML execution standards |
| `prompt-spec-writer.mdc` | Manual | Structured prompt writing for image generation |
| `core.mdc` | Always active | Project-level conventions |
| `skills.mdc` | Always active | Skill routing and invocation logic |

---

## Quick Start — New Project

Paste into Claude to begin:

```
New project: [description in 2–3 sentences]
Use the Visual Concept Lab workflow — start at Stage 01.
Run Brief Extraction first, then Category Audit.
```

After Stage 05 is complete — paste into Cursor:

```
[paste full creative-direction-document.md]
Build the page architecture per Stage 06.
Section IDs must match the Scene Breakdown exactly.
Core Tension to Protect: [copy verbatim from CDD]
```

---

## Key Files Convention

| File | Location | Created in | Used by |
|---|---|---|---|
| `creative-direction-document.md` | project root | Stage 05 (Claude) | Stage 06–08 (Cursor) |
| `story-architecture.mdc` | `.cursor/rules/` | permanent | Stage 06–07 always |
| `critic.mdc` | `.cursor/rules/` | permanent | Stage 08 on demand |
| `index.html` | project root | Stage 06 | Stage 07–08 |
