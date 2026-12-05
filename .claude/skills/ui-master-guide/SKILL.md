---
name: ui-master-guide
description: "UI Master Guide by Sir Joel — the Founder's own design and motion rulebook. Use for ANY UI work: designing or mocking up screens, building or restyling app/web UI, choosing colours, type, layout, icons, animations or gestures, and reviewing whether a screen looks real or 'too AI'. Has a NASHES section (the default for every NASHES screen) and a New App section (the default for any other new application). Always keep adding what the Founder teaches to the Learned log."
---

# UI Master Guide — by Sir Joel

Professional, real-looking interfaces. Not generic, not "AI-made". Study the reference boards in
`references/images/` (ref-01 … ref-10) before designing; they are the bar. Our work must look like it belongs
next to them, but with **our own icons, fonts and colours**, never a copy of someone else's product.

**Two sections decide the defaults:**
- **Section A — NASHES** (default for every NASHES screen, app and web).
- **Section B — New applications** (default when the Founder starts a different product).
Everything else in this guide applies to both.

**NASHES board authority (Founder, 30 Nov – 2 Dec 2026; outranks everything else in this guide):** the
Founder-approved Claude boards are the only UI source for their screens: boards 01–25, Board 52 (Plan Solo and
go-time), the 30 M5 boards and Afterglow boards 42, 46, 50 and 51, frozen in `docs/design/claude-*-source/`. Build
each screen fresh from its frozen board, exactly. Where a board and this guide disagree, the board wins; this guide
fills only what a board leaves open. The one exception is the dock (Section A), which never changes to match a board.

---

## HTML canvas review

- Start app and web UI work in the existing interactive HTML canvas. **Mobile boards are iPhone, dark mode only (Founder, 2 Dec 2026); Android and light-mode variants come later, not in board reviews.** Include the intended states, gestures, transitions and icon feedback in the first review. For websites, also preview responsive desktop and tablet widths in both themes. Use shared tokens and support system appearance and Reduce Motion.
- For NASHES, read `docs/design/NASHES_UI_REVIEW_AND_HANDOFF.md` on `main`. Extend approved Codex and Claude work. Replace an existing screen or interaction only when the Founder explicitly authorizes that scope. Save approved canvas sources and authorized implementation to the repo and record the evidence in the project work log.

## 0. Platforms, builds and appearance (Founder hard rules, 22 Nov 2026)

**Appearance**
- Every mobile app ships both light mode and dark mode.
- **Build dark mode first.** Design and finish every screen in dark mode, then add light mode on the same tokens.
- Every app's Settings has one three-way control: **Dark · Light · Match system**. It is saved per user and
  applied instantly.
- Colours live in tokens, never hard-coded, so light mode is a token swap, not a redesign.

**Platforms**
- **iOS** uses liquid glass (frosted, translucent materials and glass animations), but only where a surface
  floats over content.
- **Android never uses liquid glass.** Android gets flat, simple, opaque surfaces (solid charcoal cards, solid
  sheets, plain elevation or a hairline border) for speed and smooth frame rates. No `BlurView`, no glass
  shaders, no translucent stacks on Android. Same layout and motion, flat materials.
  In code: branch on `Platform.OS` in the shared glass component, so every screen gets the right material
  automatically.

**Optimisation (both platforms)**
- Animations run on the UI thread (Reanimated worklets), and only transform and opacity are animated.
- Images are cached and sized (expo-image); long lists are virtualised (FlashList/FlatList).
- Memoise rows; no setState per frame.
- Startup does only what the first screen needs.
- Judge feel on a release build on a slow phone.
- **NASHES performance lock (Founder, 2 Dec 2026, every board):**
  - Images go through `cachedUri` with stable cache keys, never a rotating signed-URL key.
  - Prefetch what the next swipe or page shows.
  - No remount on tab or page switches: keep pages mounted and hide them.
  - A background refresh is one small read; heavier lists reload only when something changed.
  - No animated SVG transform strings.
  - Afterglow media load from R2 before Supabase.
  - Screens open already in place: chats open settled at the newest message, held hidden until laid out, never visibly jumping or resizing.

**Builds**
- **Android APKs are development builds, not Expo Go.** They should use development-build libraries for richer,
  more professional motion: Skia, Lottie, native haptics, gesture and transition libraries, shared-element
  transitions and native bottom sheets. They are never limited to Expo Go's set.
- **iOS follows the same upgrade.** While iOS runs in Expo Go, use the Expo Go-safe version. The moment iOS
  moves to a development build, upgrade every iOS animation to the same development-build versions the APK
  uses, so both platforms match (iOS keeps glass, Android stays flat).

---

## 1. What the reference designs do (and AI designs don't)

Look at the references and copy the *principles*, never the pixels:

1. **Photo or content first.** Real photography fills the frame (masonry grids, full-bleed covers, edge-to-edge
   heroes). Chrome is small and floats over content.
2. **Quiet base, one accent.** Near-black or near-white backgrounds, neutral greys, ONE accent used sparingly (a
   heart, a primary pill, a badge). No colour floods, no tinted backgrounds, no glow halos, no "aura".
3. **Big, confident type with clear hierarchy.** One large headline ("Let's Stay Connected", "Tailored Trends"),
   a small secondary line, then content. Weight contrast does the work, not colour.
4. **Shapes are consistent.** Large radii (24–36) on cards and photos, full pills for buttons/chips, perfect
   circles for avatars and icon buttons. One radius family per screen.
5. **Floating controls are small, frosted and quiet.** Back / more buttons are 40–44 pt frosted circles at the
   top corners. Counts (likes, comments) sit in small glass pills over photos (ref-01).
6. **Pills, not boxes.** Primary action = solid pill (black on light, white on dark). Secondary = outline or
   ghost pill. Segmented filters = pills with one filled.
7. **People are the UI.** Avatar rows / story rings with thin rings, overlapping avatar stacks, presence dots.
8. **Masonry and bento with rhythm.** Mixed heights (tall + short), consistent gutters (8–12), never all cards
   the same size, never everything centred.
9. **Glass only where something floats over imagery** (call card over video in ref-02, counts over photos).
   Never glass on top of glass, never glass on a flat background "for style".
10. **Whitespace is a feature.** Fewer elements per screen. If a screen feels busy, remove, don't shrink.
11. **Restraint in effects.** No neon rims, no gradient text, no glow shadows, no emoji as icons, no decorative
    blobs. Depth comes from real shadows (soft, low opacity) and photos.

**The "too AI" checklist — if any is true, redo it:** purple/blue gradient washes; glowing borders on every card;
every card the same size; a sparkle icon everywhere; text over busy photos without a scrim; more than one accent;
centred everything; generic stock layout (hero + 3 equal cards); fake data; emoji icons.

---

## 2. Motion library (learned from the Founder; use these exact behaviours)

General physics (from the Codex animation skills in the NASHES repo `.agents/skills/` — animate-expo,
apple-design, emil-design-eng, review-animations — summarised):
- Feedback on press-**in**, commit on release. Interruptible always: animate from the current value; springs for
  anything a finger touches; carry gesture velocity into the release animation.
- Animate only `transform` and `opacity` (layout props only on small absolute elements). Never `scale(0)` —
  start at 0.9–0.97 + opacity 0. Never animate blur intensity; cross-fade a static blur.
- Origin-aware: menus, popovers and sheets grow **from the thing that opened them** and return to it.
- Enter and exit along the same path. Reduce Motion keeps fades only.
- React Native: Reanimated worklets on the UI thread, Gesture Handler, no setState per frame, haptics on
  meaningful moments only.

Founder-taught behaviours (each one is a rule):
| Pattern | Exact behaviour |
|---|---|
| **Opening a destination** | Never an iPhone-style sliding card or screen slide (Founder, 30 Nov 2026). Use the morph or transition the board defines; where it defines none, a fast fade. In-place gestures and the board's own sheets are separate and keep their motion. The iOS edge-swipe back stays. |
| **Button press** | Essential buttons only (main action, Get started, back): even shrink to 0.96 and a soft spring back. Chips, cards, rows, tiles only dim. Never squash X/Y unevenly, never rasterise glass. |
| **Save / bookmark** | Tap → pops (1.3 → spring 1) and fills with the accent; tap again empties, no bounce. |
| **Like / heart** | Tap → beats twice like a heartbeat (1.32 → 0.9 → 1.22 → spring 1) and fills red; tap again empties. Light haptic. |
| **Three dots (more)** | Never navigates. A small frosted menu (icon + label rows, ~240 pt wide) grows from the button's corner with a spring; no dark scrim, no title; tap outside closes back into the button. (WhatsApp reference.) |
| **Swipe actions on rows** | The whole row slides (solid background, so nothing shows through); full-height colour blocks are revealed edge to edge behind it, square, icon above label. Left swipe: secondary actions (e.g. Pin, Archive / More, Archive). Right swipe: Delete in red (or Unread/Unpin). Rows are full-bleed while swiping; no overlap with avatars. |
| **Search** | Tap the field → the header/title slides up and away, the field moves to the top with a back arrow, the content cross-fades to "Recent searches" (avatar row) + quick categories, keyboard up. "Clear all" asks in a small popover anchored to it; a short toast confirms. Back reverses the same path. |
| **Pull to reveal** | Pulling a list down past the top reveals a large title + stories/avatars row above the search (WhatsApp). |
| **Call shrink** | Board 51's call and voice strip, everywhere (Founder, 2 Dec 2026; the green corner pill is retired). The call shrinks into the capsule strip at the top and the app content moves down below it, never covered or overlapped. The call keeps running while you move between screens. Tap the strip to grow the call back. Animations and smoothness exactly as on Board 51. |
| **Caller sounds** | Caller hears a soft ringback beep only while someone is really ringing; "Ringing" only if someone is online, else "Calling". The people being called hear the ringtone. |
| **Chat header (Telegram)** | People row under the title; scrolling down cascades the faces into a stack that flies into the group name and vanishes; it returns only at the very top. |
| **Chat jump** | A single plain arrow (no circle) to jump to latest / first. |
| **Chat bubbles** | Small (13.5 px text), back-to-back messages from one person grouped (one name, one face, tight gap). A chat list never jumps when old messages drop off (keep the visible message anchored). |
| **Bottom sheets** | A handle at the top. Dragging the handle up opens the sheet to full screen and its content re-lays out (e.g. two side-by-side cards morph into two big stacked panels). Tapping a panel makes it bigger and reveals Continue. |
| **Choice cards** | The selected option grows; the others shrink; then a solid Continue appears. |
| **Hero photos** | Slow drift (Ken Burns, ~18 s, scale 1.02 → 1.12), off under Reduce Motion. |
| **Drag into the Dynamic Island** | A card can be dragged up into the island ("Drag to send"). The island swallows it, then blooms down into a black full-width panel (e.g. contacts) with a spring. Closing shrinks the panel back into the island. iOS only (Android: a normal sheet). |
| **Morphing dock / tab bar** | Tapping + morphs the tab bar itself into a grid panel of tool tiles (icon + label) that grows upward from the bar; + rotates to ×; closing morphs back down into the bar. Tiles dim on press. |
| **Context dock** | A small floating pill (bell, avatar) expands sideways into a full tab row (Members, Chats, Alerts) when touched, and collapses when you scroll. Long-press the avatar for a status menu (Online, Idle, Do not disturb, Invisible) that pops up from the avatar. |
| **Product swipe carousel** | Swipe: the centre item slides out while the next scales up from the side (0.8 → 1) with parallax; the info card below cross-fades its text; the price counts across. |
| **Glass lens onboarding** | A draggable glass circle (iOS) refracts the text under it. Releasing or tapping bursts out small icons that scatter and settle, then the next headline and the sign-in pills fade up. Android uses a flat circle with a scale and fade. |
| **Masonry and feed scroll** | Cards fade and rise in slightly (8 pt, 220 ms) the first time they appear, staggered 30–40 ms, never on re-render. |
| **Pay / send flow** | Tap Send, then a grid of round contact avatars. Tap one and that avatar flies (shared element) to the corner of the next screen while a white sheet rises with a huge amount and a keypad (+ − × ÷). Digits roll in; an expression ("143 × 2") resolves with the number rolling to the result. Confirming turns the figure green, then the whole screen floods green with ✓ and the amount, then it settles back home. |
| **Active tab bump** | The active icon rises into a circle that cuts a notch into the bar and slides between tabs with a spring; its label goes bold. |
| **Step progress (island)** | A black pill at the top centre: a ring that fills + the step name. On Next it grows, shows the name, then shrinks back. Replaces step chips. On iPhones with a Dynamic Island it lives in the real island (Live Activity, development build); on older iPhones and Android it is this drawn pill. |
| **Choosing from a list (onboarding/interests)** | Big photo cards in a deck: swipe right to add (stamp), left to skip, the next card rises; added ones collect as small tiles; ✕ / ✓ / undo buttons below. Never a grid of plain chips. |
| **Code / PIN entry** | Each digit pops into its box as typed, the next box glows with a blinking caret; a wrong code shakes the row red and clears; success turns green. |
| **Status screens: animate the object itself** | Never radar/pulse rings. The thing acts out its meaning: a padlock starts open and snaps shut; an age rolls up 15 → 18+; a check draws itself stroke by stroke, then the circle fills green. Text and button rise in after. |
| **Draggable sheets with resting points** | Every sheet has a grab handle and detents (resting heights): drag up to expand, down to shrink or close; let go and it springs to the nearest resting height. |
| **Bottom buttons** | Solid, opaque. Content fades out fully before them; nothing visible under or behind them. |

---

## 2b. Layout and component patterns (from the references; build them our way)

**Reference index** (`references/images/`):
- ref-01: masonry photo album, glass count pills over photos.
- ref-02: chat with photo stack and a voice note; video call with a floating glass control card.
- ref-03: soft AI chat result cards.
- ref-04: fashion shop with a giant word-mark hero, product grid with heart and price pills, and a product
  page with a stepper and a "slide to buy" pill.
- ref-05: chat list under a hero header with story avatars.
- ref-06: masonry video feed.
- ref-07: album carousel around a player.
- ref-08: social feed with story rings and a full-screen viewer with a vertical action rail.
- ref-09: discover feed and a profile with cover, avatar and stats.
- ref-10: people cards in a grid and a comments sheet under a photo strip.
- ref-11: social feed with capsule story tiles, round-cornered post photos, a count row, and separate floating
  circle buttons plus an avatar as the bottom bar.
- ref-12: city-walk planner:
  - serif headline with an ask bar;
  - an "Up next" card with a mini route map;
  - horizontal cards with duration chips;
  - a floating tab pill;
  - a map with black category pills and photo pins;
  - a "Build a walk" sheet with a photo stack, duration pills and a black CTA.
- ref-13: trip social:
  - story tiles and photo carousels in posts;
  - a map with photo pins;
  - chat with a money card.
- ref-14: billboard marketplace:
  - a light header block (logo, bell, avatar, "Explore Billboards" with weight contrast, a dark "Create your
    own" pill card) sitting on a dark body;
  - area chips;
  - big listing cards with a "Starting from" price tag on the photo and spec rows with icons;
  - a flat bottom tab bar with the active tab in a tinted pill.

- ref-15: dark social feed:
  - tab titles as weight contrast ("Подписки" bold white, "Для вас" grey);
  - bell and avatar circles;
  - rounded-square story tiles with the face in a small circle and a tiny label bubble ("GM");
  - a full-width post photo with radius 28 on one side;
  - a floating glass tab cluster with a separate + circle.
- ref-16: crypto wallet:
  - a dark rounded hero block holding the wallet switcher, a huge balance and a secondary unit line;
  - outline pills (Receive / Send) around a big + circle, plus a "Synchronized" status pill;
  - a light list below with grey row cards (icon, name, sub-amount, value);
  - a black floating icon dock.
- ref-17: bump navigation bar: the active tab rises into a circle that cuts a curved notch into the bar.
- ref-18: catalogue of 11 tab-bar styles. Pick per app, never mix:
  - minimal;
  - glass (iOS only);
  - floating detached;
  - neumorphic;
  - pill highlight;
  - centre FAB;
  - gradient;
  - outline;
  - top indicator;
  - curved;
  - iOS dock.

  Tips: 4–5 items, a clear active state, one icon style, 48 px taps, micro-interactions.
- ref-19: fintech:
  - a dark top block with greeting, total balance (cents in grey), and Add / Send / More circles with the main
    one white;
  - Money In / Out tiles;
  - a light history list with avatars, amount and status;
  - a floating pill tab bar with the active tab a black pill with its label.

- ref-20: onboarding sets (8 screens):
  - one bold flat brand colour per screen, or black;
  - a hero object (3D avatars, stacked cards, illustration) in the top half;
  - the app mark tile in the middle;
  - a short 2-line headline, one grey line under it;
  - one black or white full-width pill "Get Started", with a secondary outline pill or a "Login" link;
  - page dots;
  - a coloured curve or sheet that splits picture from text.
- ref-21: group social:
  - a chat with a group avatar stack, "● Online · 9 People", a voice note pill and a photo card in a bubble;
  - a group discovery card with a big photo, bold headline over it, interest chips and a pill of actions
    (✕ ★ » ♥, the main one filled with a warm gradient);
  - a room video grid of rounded tiles with mic icons and a bottom call pill.
- ref-22: full-screen social viewer:
  - a photo or video edge to edge, handle and caption at the top right with a small inset photo;
  - hashtag pills and a row of emoji-count pills;
  - reaction toasts stacked as dark pills (avatar, name, "send reaction", emoji);
  - a views and location line;
  - a dark comment bar with a send arrow.

**Patterns to reuse (in NASHES style):**
- **Story row:**
  - capsule or round tiles 64–80 pt, the person's face in a small inner circle;
  - the first tile is "Add";
  - rings only to show "new".
- **Post / place card:**
  - header row: avatar 36, name, light secondary line, and dots on the right;
  - then a big photo, radius 28;
  - then a count row (heart, comment, share) with numbers.
- **Floating bottom bar:**
  - either separate circle buttons plus the profile avatar circle, or one pill with the selected tab filled;
  - it floats with a soft shadow and content fades under it.
- **Ask / search bar with a friendly lead:**
  - the avatar or icon sits inside the bar;
  - the prompt reads like a person ("Tell me the vibe").
- **"Up next" hero card:**
  - a big title, small time and status chips, one line of detail;
  - a visual tile (mini map, photo) on the right.
- **Horizontal carousels:**
  - cards are 70–80% of the screen width with the next one peeking;
  - chips sit on the photo (duration, count);
  - the title sits on a bottom scrim.
- **Map screens:**
  - search pill at the top with a locate circle;
  - one row of filled category pills;
  - pins are small photo bubbles or coloured dots;
  - a bottom sheet holds the action, a photo stack and segmented pills, with one solid CTA.
- **Product / item page:**
  - a huge photo in a rounded frame, with the price pill on the photo and a heart top-right;
  - the name, then a rating line;
  - size or option pills, with the chosen one filled black/white;
  - the bottom has a quantity stepper plus one long CTA.
- **Brand carousel (Starbucks):**
  - a solid brand-colour stage with a big product image;
  - neighbours peek and scale down at the sides;
  - a white info card below changes in sync, the price and name cross-fading;
  - one black pill CTA.
- **Listing card (ref-14):**
  - a photo with a small price tag ("Starting from GH₵ …");
  - a bold title;
  - 2–3 spec rows with small icons, laid out in two columns.
- **Weight-contrast titles:** "**Explore** Billboards" (bold word plus light word) instead of colour.
- **Split hero (dark block over light body):**
  - the key number (balance, plan budget, countdown) sits big in a rounded dark block;
  - actions sit as circles under it, with the main one filled white;
  - lists sit below on a calmer surface.
  - In NASHES dark mode the body is charcoal, not white.
- **Number styling:** the big figure in display weight; cents or decimals in grey and smaller ("$30,890.60").
- **Status pills:** a small dot plus a word ("● Synchronized", "● Open now").
- **Tab bars:** choose ONE style per app from ref-18:
  - NASHES uses the floating dock (glass on iOS, flat on Android);
  - the active tab is a filled pill with its label.
- **Onboarding screen:**
  - the hero picture in the top half;
  - the app mark;
  - a 2-line headline plus 1 grey line;
  - one full-width pill CTA plus a quiet secondary;
  - dots for progress.
  - NASHES version: black background with the 3D-character art as the hero, no logo; the accent only on dots. Everything rises in, pictures drift, buttons press in.
- **Group card (ref-21):**
  - a big photo, the title on it, chips for interests;
  - an avatar stack with "+N" and a member count;
  - one action pill with the main action filled.
  - It fits NASHES groups and Nash rooms.
- **Room / call grid:** rounded video tiles in 2 columns, a mic state icon on each, and one floating call pill
  (camera, audio, mic, red end).
- **Reaction toasts:** in a viewer, reactions arrive as dark pills stacking up from the bottom, then fade.
- **Separated actions:** in a dock, icons sit in their own circles with air between them rather than in one strip.

---

## 3. Process (every UI task)

1. **Board first** for anything new: a playable board, approved by the Founder before building. Keep the boards.
   For NASHES, an approved board's frozen source is the build reference.
2. Open 2–3 references from `references/images/` that match the screen type and say which principles you take.
3. Design with real data placeholders `[like this]` — never invented places, prices, people or numbers.
4. Self-check against the "too AI" list and the motion table before showing anything.
5. **Build fresh from the board** (NASHES, Founder, 1 Dec 2026):
   - Never preserve, restyle, wrap, import or fall back to an old screen's layout, components, styles, tokens or animations.
   - Reuse only nonvisual contracts: data, services, permissions, privacy, business logic.
   - List every element and interaction on the board, build all of them, point every route at the new screen, then delete the old UI.
   - Ponytail: the smallest complete change.
6. **Wire everything to the real backend:**
   - Every action and state works on real data in real time: persistence, permissions, realtime, notifications, error and retry.
   - No mocks, fake success or dead controls.
   - If a server function, table or bucket the screen calls is missing, create it and apply it before calling the board built. `apps/mobile/scripts/check-server-functions.mjs` fails the build otherwise.
   - If something is blocked (access, credentials, native build), record it and leave the board unfinished.
7. **Accept only with evidence:**
   - Record the board revision, the element and interaction checklist, the old-UI removal and the routes covered.
   - Compare iOS and Android phones side by side with the board, visuals and motion.
   - Compiling or passing tests is not acceptance.
8. Report simply: what changed, what wasn't checked on a device.

---

## Section A — NASHES (default for every NASHES screen)

- **Approved baseline:** the Claude boards (see "NASHES board authority" at the top) define each screen. Where no board exists yet, the 22 Nov M1 v2/v3 canvas https://claude.ai/artifact/N1xbreyfU32YoFxpNmcdM4 sets the look and motion: black base, big Sora headlines, 3D characters with drifting photos, text and buttons rising in, the island step progress, solid white buttons, photo swipe cards, objects that act out their meaning. A screen with no approved board is not invented; ask the Founder.
- **Dock (Founder, locked 1–2 Dec 2026):** the original `PillDock`, Home · Groups · Saved · You, white active pill with its label, swipe along it to move the pill, reshaping in place for Afterglow. Never change it to match a new board.
- **Calls:**
  - Board 51's strip is the only minimised call and voice bar, everywhere. A voice note's strip shows only outside its own chat.
  - Board 25's group voice and video calls: the floating video window is solid, and your own camera fills it when nobody else is on camera.
  - Board 11's Nash room header is voice call only.

- **Background: black, always.** App background `#0D0F14` (deep `#07080C` for full-bleed photo screens). Dark
  mode everywhere. **Never purple backgrounds, tints, auras or washes.**
- **Accent:** purple `#A88BFF` used sparingly — selected chip, a small badge, a progress track, a link. Not on
  big surfaces, not as glow. Status colours with a symbol + words: green approve, amber warn, rose error, blue info.
- **Surfaces:** charcoal `#15161B` / `#1A1C23`, hairline borders `rgba(255,255,255,0.08–0.14)`. Glass only over photos.
- **Type:** Sora (display, bold, tight tracking) + DM Sans (UI). Big headline, small secondary line.
- **Logo (Founder, 2 Dec 2026; replaces the 22 Nov "no logo in the app" rule):** inside the mobile app there is ONE wordmark, in the Home header (the original "Nashes" artwork, 46 pt; it opens the side panel). No other in-app screen shows it. The original file stays unchanged for the splash, website, stores and press, never redrawn or typed. Written brand text is "NASHES".
- **Icons:** `NashesIcon` (Phosphor-based) and real brand icons for real brand actions (Google G, Apple, WhatsApp…).
- **Art (Founder, 22 Nov 2026):** polished 3D-animated Ghanaian characters, the feature-film close-up look (sample: `docs/design/m1-character-samples-20261122/4-closeup.jpg`): warm amber light, dark charcoal backgrounds, no purple tint, no text. Claymation is retired. Also: real venue photos for places;
  Ghanaian / Black people only; the NASHES food tile when a dish has no photo.
- **Components:** the board defines each screen's components; build them fresh in the board's files, never importing an old screen's presentation components. Where a board is silent: step progress is a small black "island" at the top that grows to show the step name and a filling ring, then shrinks back, on every Next (the purple step chip is retired, 22 Nov 2026); one frosted round back button; solid bottom buttons with a solid area behind them from their top edge down; a bounce press only on essential buttons.
- **Edges:** no dark bands or gradients at screen edges. Only exception (Founder, 30 Nov 2026): the Place Room's own photo-to-background hero blend, footer feather and the wheel's left and right fades, exactly as its board draws them.
- **Product rules:** two separate inboxes, never mixed (Founder, 2 Dec 2026): **Afterglow** has its own chats, messages and voice/video calls with friends; the **Groups tab** holds only the planning group and Nash room chats started when planning together. Budgets are private; unknown price is never GH₵0;
  readable place names, never plus codes; NASHES Intelligence is switched off unless the Founder turns it back on.
- **Canon files:** repo `CLAUDE.md`, `AGENTS.md`, `docs/design/*`, `.agents/skills/nashes-brand-director/`.

## Section B — New applications (default for a different product)

- Start neutral: pure-ish black (`#0B0B0C`) or warm white (`#F7F7F5`) base, 3 greys, **one** accent chosen for
  the brand (decide it with the Founder). Light and dark both defined from day one.
- Type: one strong display face + one clean UI face (e.g. a geometric or grotesk sans; serif only if the brand
  is editorial). Fix a 6-step scale.
- Radius family: 12 (inputs) / 24–32 (cards, photos) / full (pills, avatars). 8-pt spacing grid.
- Own icon set from day one (one library, one stroke weight). No emoji UI.
- Reuse this guide's motion table as the starting behaviour set.
- First deliverable is always a small style board + 3–5 key screens as mockups for approval.

---

## Building an approved board in the app (Founder, 3 Dec 2026)

Follow `docs/design/NASHES_BOARD_BUILD_PLAYBOOK.md` for every board. The essentials:

1. **Read the whole frozen board.** Take sizes, colours, curves and text from its `<style>`, every element and state
   from the markup, and every tap, hold, drag and toast from its script. List all of them before coding.
2. **Build fresh presentation** in `apps/mobile/boards/<board>/`:
   - Use the board kit: `C`, `F`, `E`, `Glyph`, `Press`, `Glass`, `useToast`.
   - Copy px to points as they are, and replace the board's `top:50px` with the safe-area top.
   - Put data and actions in a `use<Board>` hook.
   - Reuse only non-visual services and the shared players and viewers.
3. **Make every action real:**
   - Missing server functions are written, secured (auth and membership checks, revoke from anon), applied and
     tested on the live database.
   - New message types are encoded bodies, mapped in every preview.
4. **Smooth and fast:**
   - Cached first paint.
   - Chats as an inverted list, so they open settled.
   - Optimistic taps with rollback.
   - Realtime signal plus one small refresh read.
   - Stable image cache keys.
   - Reanimated on the UI thread for the board's CSS animations (`rise` → `FadeInDown`, `pop` → `ZoomIn`, sheets →
     Pan + `withTiming(E.sheet)`).
   - Reduce Motion respected.
   - Long people lists as two-row strips.
5. **Take over every route and caller**, delete the old screen, pass every check and a board test, log the
   differences honestly, merge `main` and push.

## Learned log (append every new lesson, newest first, with the date)

- **5 Dec 2026 — NASHES Line Art (Founder: "This is a part of NASHES, no doubt").** What's new cards are hand-drawn: white round-capped lines on charcoal `#15161B`, solid shapes `#24252A`, one purple `#A88BFF` accent per drawing, slightly imperfect curves, 14 px dotted paper texture, Sora titles, tags NEW (purple) / IMPROVED (white) / FIXED (charcoal). Each drawing draws itself stroke by stroke (about 1.1 s, staggered, purple last); tap opens a draggable sheet with Try it. Every update ships 1–3 cards drawn by the agent from the release note, approved by the Founder before publishing. Canon: `docs/design/NASHES_LINE_ART_CANON_20261205.md`.
- **5 Dec 2026 — sheets are draggable (Founder).** Every sheet has a handle and resting heights; drag up for more, down to shrink or close, a flick carries it on; a drag starts only after the finger moves, so taps on buttons inside still work.
- **5 Dec 2026 — Pick your ride is Board 18's ride sheet, always.** Getting there never makes its own ride picker; its Ride lane opens the approved ride sheet.

- **3 Dec 2026 — nothing goes soft when pressed (Founder, app-wide audit).** Scaling a view on iPhone stretches a picture of it, so photos pixelate and text blurs. Rule: only icon-sized controls (72 pt or less) shrink whole; a button with its own fill shrinks only that fill (label stays true size); anything bigger with photos or text (story rings, cards, tickets, rows, tiles) dims instead; a selected tile never stays scaled; never put a live blur inside something that scales. Enforced in `FluidPressable` and the board kit `Press`.

- **3 Dec 2026 (Founder):**
  - **The Home dock has Afterglow in the middle.** Home, Groups, Afterglow, Saved, You. Founder 3 Dec 2026 (later): no special orb; it looks and moves like the other tabs (lens, label, acting glyph on tap or swipe), and choosing it reshapes the dock into the Afterglow dock. It is part of the locked dock.
  - **Pressed text must stay sharp.** Never scale a view that holds text. A filled button shrinks only its fill layer, and its label stays at true size.
  - **No "Open" link** beside Home's Afterglow heading.

- **3 Dec 2026 (Founder):** every board is built by the board build playbook (`docs/design/NASHES_BOARD_BUILD_PLAYBOOK.md`), with nothing skipped:
  - all elements, states and taps from the frozen board, fresh presentation, real server actions;
  - cached first paint, optimistic taps, chats that open settled, UI-thread motion;
  - checks, a board test and an honest ledger entry.

- **2 Dec 2026 (Founder):**
  - **No Chat icon on Home.** The Home header is the wordmark, the bell and your photo.
  - **A flow is one continuous prototype.** Never link between artboards for a move inside the app; that jump goes black. Screens live in one artboard and hand over with a shared-element move while both sit on the same dark base.
  - **Motion is fuller and smooth:** a soft spring (about 1.5 % overshoot, 0.6–0.7 s) on every move, content rising in staggered, and every element responds to touch. Keep the look simple: fewer lines per card.
  - **Boards are iPhone, dark mode only.** No Android or light-mode variants on boards for now; light mode is applied later.
  - **New features start as their own Claude design canvas** (e.g. the Up Next Shelf), reviewed in rounds of about 15 boards, reusing approved boards for moments they already cover.
  - **One wordmark in the app, in the Home header.** This replaces the 22 Nov "no logo inside the app" rule.
  - **Afterglow chats live in Afterglow.** Afterglow has its own messages and voice/video calls, kept separate from the Groups tab's planning chats. This replaces "Chats live only in the Groups tab".
  - **The dock stays** (Home, Groups, Saved, You). Never change it to match a new board; where a board draws a different dock, keep the current one.
  - **Board 51's call and voice strip is the one way calls minimise, app-wide** (Afterglow chats, Groups, Nash rooms, group plans). The call shrinks into the top capsule, content moves down below it and is never covered, and the call keeps running across screens. The 17 Nov green corner pill is retired.
  - **Board 46's photo viewer, and tap anywhere to dismiss the keyboard**, apply wherever a photo opens or a keyboard shows.
  - **Performance lock** for every board (see section 0): `cachedUri` with stable keys, prefetch, pages kept mounted, one small background read, Reanimated on the UI thread, R2 first for Afterglow.
  - **Working-functions lock:** never leave anything non-functional. A missing server function, table or bucket is created and applied before a board counts as built, and the build fails otherwise.
  - **Scope:** 60 boards (01–25, 52, M5 1–30, and 42, 46, 50, 51 from Afterglow, with 51 first).
  - Board 51 polish: the voice strip shows only outside its own chat. Group video window is solid, and your own camera fills it when you're alone on camera. Board 11's Nash room is voice call only. Chats open already settled, newest first.
  - A group plan locks only when every member has voted, agreed the time, set a budget and is ready. The app says so plainly when someone isn't.
- **1 Dec 2026 (Founder):**
  - **The whole previous native UI rebuild is rejected: redo everything from the Claude boards.** No old layout, component, style, token or animation survives, not even as a fallback. Reuse only data, services and permissions. All earlier UI acceptance is revoked.
  - **Every board is a full working experience,** wired to the real backend with tests, never visual only.
  - **Board 52 is the only authority for Plan Solo and go-time.**
  - **The dock went back to the original `PillDock`,** with its swipe motion and the Afterglow reshape.
- **30 Nov 2026 (Founder): Claude boards only.**
  - Rebuild one screen at a time from its board: exact fonts, glyphs, sizes, positions, scrolling, holds, menus, timing and transitions.
  - Buttons and labels open their destination seamlessly, never with a sliding card. The board's in-place gestures and sheets are separate.
  - Accept a screen only side by side on iOS and Android phones.

- **30 Nov 2026 (Founder, final warning): an approved board replaces the old screen completely, every element included.** If the old had 4 icons and the board has 5, build the board's 5; never keep the old 4 in the new look. Build the board's design, animation, micro-interactions, stability, dynamics, bubble and emoji types, everything. Nothing of the old is preserved; only data services, routing and security stay. Before calling it built, list every element and interaction on the board and check each one in the app. Always build with this skill.
- **30 Nov 2026 (Founder, critical): never build without the skill, never rush, and test what you build.** Founder found many broken pieces (a stuck double-tap heart that never unlikes, an overboard bounce, call and voice bars in a corner that covered the header, a viewer showing the photo twice with neighbours bleeding in, a board that crashed on open, a DM that crashed on open).
  - Before any UI build or board: load this skill and `nashes-interaction-design` (and its `references/whatsapp-chat-patterns.md` for chat work). Follow them; do not improvise patterns.
  - Every fix is a board first, fully animated and playable (drag, tap, swipe, icon motion, morphs), for the Founder to check. Build only after approval, exactly as approved.
  - Play every board end to end in a browser before showing it, and run its logic headless for every screen. A board that throws is never shown.
  - Native: test every gesture path mentally and in code review: toggles must toggle back (double-tap again unlikes), animations must end (nothing stays on screen), worklets never capture native functions (Keyboard, Haptics, router).
  - Motion stays gentle: small rise and fade, no visible overshoot; springs damping 20 or more for UI.
  - Bars for a minimised call or voice note: full-width band under the status bar, the app slides down as a rounded card (WhatsApp behaviour in NASHES style). Never a corner pill, never covering the header.
  - Fix the failing tests you find, even ones you did not break.

- **29 Nov 2026 (Founder, critical): NASHES must feel fast, responsive and alive everywhere, never rigid.**
  - **Every board animates everything** so the Founder can see it and correct it before code: sheets (rise, drag up/down between heights, drag down to close), buttons (press spring), reactions (double tap pops a heart), swipes, tab and state changes, loading, success and error. A static board is not ready for review.
  - **Sheets are draggable**, and their heights mean something: drag up turns a short list into the full list (Recent photos become All photos; a few people become everyone); drag down returns or closes. Use a quick spring (about damping 26, stiffness 320, mass 0.8), never a slow timed slide.
  - **Respond at once:** open within about a quarter second, reuse what is already loaded (remembered photo links, recent photos), never wait for the network to show the first frame.
  - **Tap anywhere to dismiss the keyboard** (lists use "handled" taps and dismiss on drag; empty space and headers close it). Picking and Send keep working while the keyboard is up.
  - **The NASHES like is the purple heart** (#A88BFF, emoji 💜). Double-tap a chat bubble to love it: a big purple heart pops over the bubble and lands as the reaction. No red hearts.
  - **Tap a reply's quote to jump to the original message**, which glows briefly (WhatsApp).
  - **Never visibly resize the screen** for a call or voice-note bar; the screen must not look compacted and then restore.
  - **Home never reloads on its own** when you come back; it refreshes only when you pull.
  - **Plan flows are complete mini apps** with striking aesthetics and motion, not generic forms.

- **27 Nov 2026 (Founder reference videos: WhatsApp hold menu and voice note):**
  - **Hold a message:** the chat blurs (solid dim on Android). The held bubble lifts *where it sits*, not in the centre. Six quick reactions and a + rise above it, the emoji popping in one after another. The menu opens under it: Reply, Forward, Copy, Delete, then More… which swaps the menu in place for the rest. The + opens a sheet with every emoji, grouped, with category chips. If it would leave the screen, everything moves up together. Learn from WhatsApp, but restyle it in NASHES.
  - **Swipe right on a message to reply.** It follows the finger with some give, the reply arrow fades in, it ticks past the line and springs back. A chat that cannot be dragged feels "too rigid".
  - **Voice note recorder:** hold the mic to record, let go to send. While holding, the composer shows a blinking red mic, the time and "‹ Slide to cancel". Slide left to cancel, slide up to the lock to keep recording hands-free. Locked, a panel shows the time with a live waveform growing from the right, then Delete, a red Pause and the white Send. **Paused:** the waveform turns into a playable preview you can scrub, with its length, and the red mic carries on recording. Send works from either state.
  - **Voice note bubble:** the sender's photo or Nashling with a small mic badge, play, a waveform with a dot at the play head that you can tap or drag, and the length. While it plays, the photo becomes a 1x / 1.5x / 2x speed pill.
  - **Home feeds** look like Afterglow Explore: two columns of photo cards inside the 20pt margins, tall and short in turn. Never a long list of piled rows. The For you / Trending / Nearby / Partner choice is **one selector track** with a sliding highlight you can tap or drag. It is not separate floating pills that scroll off the edge.
  - **People always have a face.** Every alert, message or row about a person shows their photo or Nashling (whichever they chose). It is never an empty icon.

- 2026-11-27 — FLOWS ARE COMPLETE (Founder): every button gets its route, screen, board and end, even if the flow is 10+ screens. Never build one screen and leave the screens it leads to unbuilt or old.
- 2026-11-27 — EVERY BUTTON WORKS (Founder): every button, three-dots menu and corner icon, on every board and screen, has a real function — never decoration. On a board, note what each control does; when building, wire each one (own vs others variants: your post = change audience / delete, someone else's = report) and check them all before calling the screen built.
- 2026-11-27 — NON-NEGOTIABLE (Founder): an approved mockup REPLACES the old screen completely. The app must look exactly like the board (layout, components, copy, sizes, colours, animations). Discard the old screen (Codex's or any earlier one); never keep it and apply small changes. Rebuild the screen from the board source, then wire the real data in. "If I say do something, just do it."
- 2026-11-27 — ONE NAME: Friend Spot and Afterglow are merged and always called **Afterglow**. Friends, requests and finding people live inside Afterglow. The activity page gets its own name, proposed **Pulse**. Afterglow's bar icons act out their meaning when tapped.
- 2026-11-27 — REFERENCES ARE LESSONS, NOT LOOKS (Founder): learn behaviour, structure and motion from Instagram, WhatsApp, Telegram and Apple, then design it in NASHES's own style. Never a look-alike: no Instagram-style dock, icons, profile or inbox, and no WhatsApp-style call control grid. Use NASHES signatures: white active pill with its label, Sora weight contrast, masonry, big hero photo that shrinks into the header, purple only as a small accent, NASHES glyphs, glass on iPhone and solid on Android. Every screen is animated.
- 2026-11-27 — AFTERGLOW IS ITS OWN SOCIAL ENGINE (Founder): it has its own messages, texts and voice/video calls, separate from the planning group chats in the Groups tab, which are only for chats started when planning together. Design Afterglow's inbox, DM thread and calls from the Instagram/WhatsApp lessons above, inside Afterglow. It still integrates with planning: share places, plans and posts across, and start a plan from Afterglow.
- 2026-11-27 — FROM THE FOUNDER'S RECORDINGS (WhatsApp Updates and status viewer, Instagram profile/feed/reels/inbox/DM, WhatsApp chat/voice notes/calls). Use them for Afterglow, Chats and calls:
  - **Status / Stories viewer:** full-bleed photo with segmented progress bars at the top. Header: avatar, name and time, and a ⋯ menu. The caption sits low over a soft fade. At the bottom: a views count (eye icon) on the left, and Boost and Share on the right. Swipe up opens the viewers list (name and time per row). Long-pressing a voice note or reply shows an emoji reaction row, then Reply / Forward. The ⋯ menu grows out of its button (Forward, Share, Advertise, Delete in red).
  - **My status list:** each post is a row with a thumbnail ring, "N views" and the time, plus ⋯. "Add status" goes last. The Updates tab shows round story rings in a horizontal row, then Channels.
  - **Profile (Instagram):** avatar with a story ring, name and verified tick, then posts / followers / following in big numbers. Bio, links and "Followed by" with faces. Buttons in a row: Following ▾, Message, Email or Contact. A "Your dashboard" card for the owner. Grid / Reels / Tagged tabs with icons, then a 3-column grid with view counts on the tiles.
  - **Feed / reels:** full-screen media. The right rail holds like, comment, repost, send and save, each with a count. Avatar, name and caption at the bottom left. "Add comment…" pill at the bottom. A double tap pops a heart.
  - **Inbox (Instagram):** search pill ("Search or ask…"), Notes bubbles over avatars in a row (Your note, Map), filter chips (Primary / Requests / General) with count badges. Rows show avatar, name, last activity ("Sent a reel · 3d") and a blue unread dot.
  - **DM thread:** header with avatar and name, plus call and video icons. Shared posts are cards. Long-press shows reactions, then Reply / Save reply / Forward / Delete for you / Report (red) / More. The composer pill holds camera, mic, image, sticker and +.
  - **WhatsApp chat:** dark patterned wallpaper. Voice notes show a waveform with the speed (1.5x) and "Transcribe". Hold the mic to record: a timer, a live waveform, a trash can and a red pause. Calls in the thread are cards ("Voice call · No answer", "Record voice message"). The + attach sheet is a grid: Photos, Camera, Location, Contact, Document, Poll, Event, AI images. "Send to" sheet: search, then Frequently contacted, then Recent chats with round checkboxes.
  - **Calls:** a big round avatar in the centre with the name and "Calling… / Ringing…" above it. Speaker / Video / Mute in round glass buttons, then More / End (red) / Share. Minimised, the call becomes a green "Name · Ringing" bar at the top of the chat with a red end button. Failures are a centred card with OK.
- 2026-11-27 — Home spacing (Founder): cards and panels never run to the screen edges. Keep a side gutter on every row (about 20). Nothing touches both edges unless it is a full-bleed photo by design.
- 2026-11-27 — Nashit is NEVER a separate card. Plan solo and Plan together are NOT on Home: they open from one Plan item in the sidebar (tap it, then choose).
- 2026-11-27 — Mini apps: NASHES holds many built-in mini apps (Afterglow first). Each has its own home, navigation and profile, deeply synced with NASHES's account, friends, groups, plans, places and chats. It is NASHES's own, never a separate app.
- 2026-11-27 — Splash must be quick and smooth: the white wordmark and the island opening must never lag. Keep it short and run it on the UI thread.
- **26 Nov 2026.** Restore the NASHES dock to Home, Groups, Saved and You at its original size and safe-area position. Review Plan and Friend Spot as separately labeled Home actions before building. Keep Transport as a compact header above the route and travel choices. When the Founder asks for a fresh HTML, create a separate review with both platform and theme variants. Android mounts opaque surfaces without glass, invisible gradient layers or native video players for still cards. Preserve the approved planning artwork.

- **25 Nov 2026.** Design every screen to a premium, human-crafted standard with one unmistakable next action. Build the visual idea through type, composition, real imagery and motion. Review 15–16 related boards at a time on the shared HTML canvas. Include all essentials and motion with both themes and both platforms. The NASHES handoff on `main` records the six-item dock, Plan morph, Friend Spot with Afterglow, and required venue details.

- **25 Nov 2026.** Use the existing interactive HTML canvas for first review, with both themes on iOS and Android and intended animations included. Match approved NASHES icons across preview and product, including the Motion Lab Plan solo and Plan together glyphs. Log approved screens and new lessons so Claude or Codex can continue from the same source.

- 2026-11-23 — MOTION LAB RULE (Founder, locked): every animation (new or changed) gets its own Motion lab, an interactive simulation the Founder can tap, drag and hold on his phone. He tests it there and approves it before any of it is coded. No motion is built from a description alone. Founder approved everything in the first Motion lab (https://claude.ai/artifact/2kb5JHvjsiaFoYd1ytExRd) on 23 Nov 2026.
- 2026-11-23 — Bug fixes from the Founder's screenshots. (1) The bottom action row must never fade out while scrolling: its half-faded frames showed the list through the button as soft, doubled text. It now always stays solid. (2) The Home header gets a solid backing once content scrolls under it, and its pills are tinted about 72% so nothing shows through.
- 2026-11-23 — FROM THE FOUNDER'S RECORDINGS (Telegram dock, iOS search, Apple Maps). Simulate every new motion and get approval before coding (Motion lab: https://claude.ai/artifact/2kb5JHvjsiaFoYd1ytExRd). Dock at Telegram speed: the switch takes about 0.2 s, and the whole thing including the icon's own move is done by about 0.35 s. While it travels, the selected pill becomes a clear glass lens that is slightly taller than the dock and magnifies what is under it, then settles back to the solid pill. On a drag, the lens follows the finger. Icons act out their meaning once when tapped, then stop (Telegram's phone rings). For example: a bell swings, a pin drops, a bookmark drops and fills, the people in a groups icon gather, a bolt strikes. Never a generic grow, nod or pop. Search (iOS): a soft light passes through the field, the icon and words glide from the centre to the left, the field narrows and Cancel slides in from the right (about 0.32 s). Cancel reverses all of it. Apple Maps feel: chips light up with a quick sweep when chosen, and a menu chip grows its menu out of itself. A card sinks a little (0.97) under the finger with a soft light where you touch and springs back on release; holding it lifts a preview. A small confirmation toast rises from the bottom. Bug lesson: the screen-edge scroll blur must never paint over buttons or text that sit above it, which showed as soft, doubled text.
- 2026-11-23 — Home's For you / Trending / Nearby / Partner tabs are NOT purple (neutral white selection). Purple only for small selected chips. Nashling cards show ONE picture (two stacked layers looked doubled). The dock must never re-render while swiping: one UI-thread value drives pill, widths and icon cross-fades; the tab opens on release.
- 2026-11-23 — ANYWHERE, ANY TIME (Founder, locked): never assume Accra or Kumasi (use the person's area / "near you"; city pills only when the data says so) and never frame plans as tonight/night only (any time of day). Wordmark inside the app: Home header only.
- 2026-11-23 — Island opens on PRESS AND HOLD (Founder switched back from tap); same detach/reattach morph. Spending and the profile photo are REQUIRED in onboarding: never a Skip on them. Approved boards are built exactly; old screen parts removed.
- 2026-11-23 — GLASS + ISLAND (Founder): on iPhone everything that floats (back arrow, round controls, pills, sheets, dock) is glass but mostly solid: about 72% opaque, only 25–30% see-through, blurred, no rim lines; buttons stay 100% solid; Android uses solid surfaces. Scrolling: content fades out softly at the top and bottom edges (Telegram / Apple), never a hard cut. Island: ONE TAP opens it; a drop stretches out of the island on a thin neck, the neck snaps, the drop swells into the card; tap outside or swipe up runs the same path back and melts into the island (metaball: blur + alpha threshold; approved simulation canvas 74MFush6be8Ahvw58rmBUo); ~0.46 s open, ~0.4 s close, eased, no bounce; words show only once the card has formed. Dock: draggable to switch tabs, no contour lines.
- 2026-11-23 — HARD RULES (Founder, locked): approved mockups are built EXACTLY (layout, components, copy, sizes, motion), nothing of the old screen kept; compare the build to the board before calling it built. NO text or content ever shows through or behind any button anywhere; the area behind bottom buttons is solid from the button's top edge down (a fade only above it). Thin-line Phosphor icons; no contour lines; half bounce, fast; purple for selections; dock Home/Groups/Saved/You with a white active pill (glass iOS, solid Android).
- 2026-11-23 — ICON RULE (Founder: "stick to the new icon set"): thin-line icons in one family, like the M2 mockups: Phosphor (MIT licence, free for commercial use, already in the app as NashesIcon) in its regular/thin line weight, never filled except a selected or saved state (filled bookmark, red heart). One stroke weight per screen, rounded ends. Glyphs that mean something act it out when tapped (Nash it bolt strikes like the padlock shuts; people icons pop together; bookmark pops and fills). Brand logos only for that brand's real action. Selections use the purple accent; main buttons stay white.
- 2026-11-23 — STRICT (Founder): nothing may show through any button. White, dark, glass or any other button is fully solid; text and content always go behind it, never visible through it. Translucent glass on buttons also made them dim and re-brighten on iPhone, so buttons are solid fills. No contour lines: no thin outlines or hairline rims on shapes, fields, cards or the back button (lines only for a state, like the active code box or an error). Island and sheet springs: about half the bounce we had (damping ~26, stiffness ~420), fast and responsive. Every onboarding screen has a back arrow.
- 2026-11-22 — Splash "the island opens the day" (Founder): black screen, the original NASHES wordmark shown in white grows in the middle, shrinks away up toward the island, then the black island stretches open like a door onto the first Opening picture and dissolves into the Opening screen. The wordmark is only tinted white, never redrawn.
- 2026-11-22 — Island press and hold (Founder): holding the step island opens a detached black card that grows out of it, with the step name, "Step n of 8", one line on why NASHES asks, and every step with ticks for done ones. Tap outside to close; haptic on open. Also: Create account picks the way in first, then the age check, before anything is typed; the splash is removed until a new one is approved.
- 2026-11-22 — Founder approved M1 v2 ("maintain this"). Fixes: centre the card deck (an entrance animation that ends in transform:none wipes a translateX centring — position with left instead); check draws then fills green; padlock open→shut; age rolls to 18+; no radar rings; sheets drag with resting points; island goes into the real Dynamic Island on newer iPhones.

- 2026-11-22 — Founder on M1 v1: purple step chip looked unprofessional (now the island); designs too simple, need polish and motion everywhere; choices as swipeable photo cards; animated code entry; nicer nationality sheet.

- 2026-11-22 — NASHES art is generated with Nano Banana 2.1 (Hedra), using `docs/design/m1-character-samples-20261122/4-closeup.jpg` as the style reference. Not Seedream, not GPT Image. Avoid awkward selfie crops (phone cut off at the frame edge).

- 2026-11-22 — NASHES art must vary place and time: not only Accra/Kumasi and not only night. Mix daytime, golden hour and evening; beaches, hills, markets, cafés, parks, homes, towns across Ghana and beyond.

- 2026-11-22 — Art direction: polished 3D-animated characters (close-up sample 4), claymation retired.

- 2026-11-22 — No Nashes wordmark/logo on any screen inside the mobile app in the new designs.

- 2026-11-22 — ref-20 to ref-22: onboarding sets (hero, mark, 2-line headline, one pill), group social (chat
  with voice note, group card with action pill, room video grid), full-screen viewer with reaction toasts.

- 2026-11-22 — ref-15 to ref-19: dark social feed with weight-contrast tabs, wallet and fintech split heroes,
  bump tab bar, the 11-style tab bar catalogue. Video: the send-money flow (avatar fly, keypad number roll,
  green success flood).

- 2026-11-22 — Appearance: every app has light and dark; dark is built first; Settings has Dark · Light · Match
  system. Reference ref-14 (light header on dark body, listing cards).
- 2026-11-22 — Platforms: iOS liquid glass, Android flat and fast (no glass). APKs are development builds that use
  development-build animation libraries; iOS upgrades to the same once it moves to a development build. Both
  are optimised hard.
- 2026-11-22 — Videos: drag-into-Dynamic-Island panel, Starbucks product carousel, glass lens onboarding,
  morphing + tab bar into a tool grid, context dock with status menu. Images ref-11 to ref-13: social feed,
  city-walk planner with map sheet, trip social with photo pins.

- 2026-11-22 — Founder: designs looked generic and "too AI"; purple everywhere did not complement the design.
  Start over from the references in `references/images/`. Black backgrounds in NASHES, accent only.
- 2026-11-17 — WhatsApp recordings: swipe actions, three-dots menu, search transition (see motion table).
- 2026-11-17 — Call shrink morph to top-left pill; swipe up morphs, swipe down slides; small enough for the notch.
- 2026-11-17 — Save pops purple, heart beats red; three dots never navigate.
- 2026-11-17 — Use-in-my-Nash sheet drags to full screen; cards morph into stacked panels; selected grows.
- 2026-11-16 — Bounce only on essential buttons; nothing behind bottom buttons; small step chips; Telegram chat header.

**Sources merged:** Founder instructions and recordings (Nov 2026); Codex animation skills in the NASHES repo
`.agents/skills/` (animate, animate-expo, apple-design, emil-design-eng, review-animations, improve-animations,
find-animation-opportunities, animation-vocabulary). Grok's notes were not found locally — add them here when
the Founder shares them.
