# NASHES Line Art — the NASHES way of drawing (Founder, 5 Dec 2026)

The Founder approved this drawing style as **part of the NASHES brand**: "This is a part of NASHES, no doubt."
It began as the What's new cards (canvas [Map round 2](https://claude.ai/artifact/H9H6kUzCqBCGjmutsciyoY), board
`WhatsNew.dc.html`, source frozen in `docs/design/claude-map2-source/`).

## The look

- **White hand-drawn line art on charcoal.** Card `#15161B`, solid shapes filled `#24252A`, lines `#F7F8FB`.
- **One touch of purple** (`#A88BFF`) per drawing: the thing that matters (a badge, a route, a progress bar, a spark).
- **Hand-drawn, not geometric.** Round caps and joins, stroke 2.2–3 on a 260 × 300 card, corners slightly off,
  curves drawn with Q/C so nothing is a perfect rectangle or circle.
- **Dotted paper texture** behind the drawing: 1 px dots, white at 5 %, every 14 px.
- **Type:** Sora for titles, DM Sans for text. Tags: **NEW** (purple), **IMPROVED** (white), **FIXED** (charcoal).
- No photos, no gradients, no emoji, no 3D, no other accent colours.

## The motion

- The drawing **draws itself stroke by stroke** when it comes on screen (stroke-dashoffset, about 1.1 s each,
  staggered 0.1–0.3 s; the purple accent comes last).
- Tap a card and it rises as a draggable sheet with the drawing large, the full note and **Try it**, which opens
  that part of the app. Drag down to close.
- Reduce Motion shows the drawing already drawn.

## Where it is used

- **What's new** on the App update screen: every release (required, below).
- Later, only with the Founder's OK per surface: empty states, feature introductions, Live Activity explainers.

## Every update ships its drawings (all agents)

Drawings are not generated on the phone. Each update is drawn by the agent that prepares it:

1. Write the release note in plain words: 1–3 headline changes, plus short lines for small fixes.
2. Draw one card per headline change in this style, as a small SVG added to the app's line-art set (bundled in
   the app, so nothing downloads), named by a short key (for example `live`, `map`, `dock`).
3. Add the rows to `public.app_whats_new` (tag, title, body, art key) in a migration that ships with the update.
4. Show the Founder the cards on a canvas and get approval **before** the update is published.

Once published, every phone that gets the update shows its cards automatically, drawing themselves. The Founder
does not need to describe each drawing: the agent draws from the release note, and the Founder approves or asks
for changes.

Status: style approved 5 Dec 2026. The app's What's new still uses photos until the line-art set is built
(the `art` key and the bundled SVG set are the next build step).
