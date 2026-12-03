# How to build a NASHES board (playbook for every agent)

Founder request, 3 Dec 2026: "Leave detailed instructions about how you code boards, with everything, without bypassing
the essentials, so the boards perform as smoothly and efficiently as seen."

This playbook is how boards 17–25 (Batch C and D), 42, 46, 50, 51 and 52 were built. It is binding for Claude, Codex,
ChatGPT, Grok and any future maintainer. It does not relax any Founder lock in `CLAUDE.md` or `AGENTS.md`. Where they
are stricter, they win.

---

## 0. Before you write a line

1. **Start from current `main`.** Other sessions push often (Codex, other Claude sessions on Up Next, M5).
   - Run `git fetch origin main && git merge origin/main` before you start and again before you push.
   - On a conflict, take the other session's version of anything outside your board and redo your part on top. Never
     force-push.
2. **Read the frozen board, all of it.** The boards live in `docs/design/claude-boards-source/*.dc.html`,
   `claude-m5-source/`, `claude-m3-afterglow-source/` and `claude-board52-source/`. Read three parts:
   - the `<style>` block: exact sizes, colours, radii, fonts and the `cubic-bezier` curves;
   - the markup: every element, every `sc-if` state, every `aria-label`;
   - the `class Component` script: what each tap, hold and drag does, every toast text, every state change.
3. **Write the inventory** as a list in your head or the ledger:
   - every element and every interaction;
   - every state: empty, loading, error, offline, locked, the other person's view;
   - every toast and every menu item.
   Each of them must end up working. "Every button works" (Founder, 27 Nov): no inert control, no fake success.
4. **Find the real backend for each action** before you build UI:
   - Grep `apps/mobile/services/` for an existing service and reuse it (`roomActivity`, `live-trip`,
     `friend-messages`, `chat-inbox` and so on).
   - Check the live database. With the Supabase MCP, run
     `select proname from pg_proc join pg_namespace n on n.oid=pronamespace where nspname in ('public','private') and proname ilike '%x%'`
     and read `information_schema.columns`.
   - If a function or table is missing, create it (section 3) before the board can count as built.
5. **Find every caller and route** of the old screen: `grep -rn "OldScreen\|/route" apps/mobile`. The new board
   must take over every entry: routes in `app/`, modals opened from other screens, push-notification routing in
   `app/_layout.tsx`, and inbox previews.

## 1. Files and structure (copy this shape)

```
apps/mobile/boards/<board>/
  <Board>Screen.tsx   presentation only: layout, styles, motion, taps
  use<Board>.ts       data and actions: loading, optimistic updates, server calls, errors
apps/mobile/services/<thing>.ts   server contracts (RPC wrappers, encode/decode, upload); no UI
apps/mobile/app/<route>.tsx       one line: export {default} from '../boards/<board>/<Board>Screen';
supabase/migrations/<timestamp>_board<NN>_<name>.sql   any server change, applied with the MCP
apps/mobile/scripts/board<NN>-<name>.test.mjs          node:test checks (logic + source contract)
```

- **Presentation is fresh.** Build it from the board's CSS, never from the old screen. Use the board kit in
  `apps/mobile/boards/kit.tsx`, which is copied from the board CSS:
  - `C` (colours), `F` (fonts: Sora / DM Sans weights) and `E` (the board's easing curves);
  - `Glyph`: 24-unit line icons. Paste the board's SVG `d` path, stroke 1.6;
  - `Press`: the springy press, scale `.96` by default, `PRESS_IN` / `PRESS_OUT`;
  - `Glass`: blur on iPhone, solid charcoal on Android;
  - `useToast()`: the board's white toast pill under the top bar.

  Do not import old presentation components: `SoloScreen`, `GlassRow`, `OnbButton`, `CrewFace`, `NashesIcon` and
  so on.
- **Reuse non-visual parts** that already work: services, models (e.g. `trip-share-model.ts`), the voice player
  (`FriendVoicePlayback`), the voice recorder (`VoiceComposer`), the group call host (`openGroupCall`), the Board 46
  photo viewer (`FramedImageViewer`).
  - When a shared piece needs one more case, extend it with one small optional field. For example, `VoiceTrack.room`
    plays group-chat voice notes through the same player.
  - Never fork a second copy.
- **Delete the old screen** once every caller points to the new board: `git rm` it and grep again to confirm it is
  gone. Keep functional services. If a big legacy file still serves other screens (e.g. `SharedRoom.tsx`), leave it
  and record the remaining cleanup in the ledger.

## 2. Matching the board exactly

- **Units:** board CSS px = React Native points. Copy them as they are: `font:700 15px 'DM Sans'` →
  `fontFamily:F.dm7,fontSize:15`. Keep `letter-spacing`, `line-height`, `border-radius`, padding and gaps.
- **The board's 390×844 frame** puts the top bar at `top:50px`. In the app use `useSafeAreaInsets().top + 8`
  instead, and add the bottom inset under footers.
- **Copy text word for word** from the board.
  - `[Brackets]` are placeholders: show real data there, never the bracket.
  - The board's demo names (Esi, Ama) are real people's names from the data.
  - Place-specific words follow the Founder rules: anywhere, any time, never "tonight", never assume Accra/Kumasi.
- **Motion:** translate each CSS animation into Reanimated on the UI thread. Mapping:

  | CSS | Reanimated |
  |---|---|
  | `@keyframes rise` (opacity 0, translateY 14) | `FadeInDown.duration(…)` |
  | `fadein` | `FadeIn.duration(200)` |
  | `pop` (scale .6) | `ZoomIn.duration(300).easing(E.pop)` |
  | a staggered list | `.delay(i*35)` to `.delay(i*60)`, the board's step |
  | sheets (`sup`) | `FadeInDown` + a Gesture Pan that follows the finger and snaps with `withTiming(to,{easing:E.sheet})` |
  | a toggle indicator (`transition: transform .45s cubic-bezier(.22,1.1,.36,1)`) | shared value + `withTiming(…,{duration:450,easing:Easing.bezier(.22,1.1,.36,1)})` |
  | a custom drop (`bdrop`) | `new Keyframe({0:{…},100:{…,easing:Easing.bezier(...)}}).duration(550)` |

  - Every animation respects Reduce Motion: `useReducedMotion()` gives a plain fade or nothing.
  - Never animate SVG transform strings. Never animate layout on the JS thread.
- **Gradients:** only where the board draws one (`.band` top fade, `.foot` bottom fade, photo shading). The
  founder-locks check rejects dark gradients. Add the file to the exemption list in `scripts/check-founder-locks.mjs`
  with a comment naming the board's CSS class.
- **No sliding destination screens.** Routes fade (the root Stack is `animation:'fade'`). In-board sheets and menus
  are not destinations, so they may move.
- **Lists that can get long** (friends, crew): a horizontal **two-row strip**, using
  `columns(list)` → `<View style={{gap:14}}>{col.map(...)}</View>` inside a horizontal `ScrollView`, never a
  flood of items appearing one after another (Founder, 2 Dec).
- **The dock never changes.** Board 51's call strip and Board 46's photo viewer are used app-wide.

## 3. Backend: real, live, tested

- **Every action hits the real server.** No mock data, no local-only fake success, no "coming soon".
- **Write the SQL migration** in `supabase/migrations/`. Apply it with the Supabase MCP `apply_migration` (project
  `tjypzdqsxffgavoslsxw`), then commit the same file.
  - Before applying, read the live definition of anything you replace:
    `select pg_get_functiondef('schema.fn(args)'::regprocedure)`.
- **Server rules every function follows:**
  - `security definer set search_path=''`, fully qualified names.
  - Check `auth.uid()` and membership first (`private.can_access_nash`, `private.can_access_chat_photo`,
    `private.friend_blocked`, `private.live_trip_friend`).
  - `revoke all … from public,anon` and `grant execute … to authenticated`. Grant `anon` only for a deliberate
    public link, such as the trip link `read_nash_live_trip_link`, which takes only a hashed token.
  - Private tables live in `private` with RLS on and no grants.
  - Idempotency: the client sends ids (`client_message_id`, `p_id uuid`). A retry with the same id returns the same
    result, never a duplicate.
  - Secrets and tokens: store only a hash (`extensions.digest(token,'sha256')`).
  - Pushes: reuse the patterns in `private.deliver_nash_alert` / `deliver_social_alert` / `deliver_user_alert`
    (`net.http_post` to Expo, wrapped in `exception when others`), respect quiet hours unless urgent, and put a
    `type` in `data` that `app/_layout.tsx` routes.
- **Test on the live database right after applying.**
  - Wrong tokens and other users return null or `not_authorized`.
  - Run a real user's read by setting `request.jwt.claims` inside `execute_sql`.
- **Encoded chat bodies:** to add a new message type without new tables, encode it like
  `[nashes-room-voice:v1:<path>:<ms>]`.
  - Decode it strictly; anything malformed shows as plain text.
  - Map it in every preview: `services/chat-inbox.ts messagePreview`, the push bodies, and the reply/pin labels.
- **Then run `node scripts/check-syntax.mjs`.** It fails the build if the app calls a function that is missing from
  the live database.
  - Refresh `supabase/live-functions-outside-migrations.txt` when SQL was applied outside `supabase/migrations`.
  - Add any new storage bucket to `supabase/live-buckets.txt`.

## 4. Speed and smoothness (Founder performance lock)

- **Instant first paint.** Show cached data before the network: `peekRoomView`/`rememberRoomView`,
  `cachedChatPhoto`, `readScreenCache`. Then refresh.
- **Chats open settled** (like WhatsApp). Use an **inverted** `FlatList` with newest-first data, so it opens at the
  newest message without scrolling into place.
- **Taps answer at once (optimistic):**
  - Update local state immediately: save, like, vote, react, quantity, mark read.
  - Call the server; on refusal, roll back and show the board's error toast.
  - Pending outgoing messages show at once with "Sending…" from an in-memory outbox (never AsyncStorage for private
    chat).
- **One small read per refresh.** Use a realtime revision signal (`nash_room_changefeed`) plus a slow safety poll
  (12 s) and focus refresh. Reload heavy lists only when something changed. Polling only while focused and the app
  is active (`useFocusEffect`, `AppState`).
- **Images:**
  - Load through `cachedUri(...)` / expo-image with a **stable `cacheKey`** (the storage path, never a rotating
    signed URL).
  - Cache signed URLs until shortly before they expire (`roomMediaUrl`).
  - Prefetch what the next swipe shows.
- **Keep pages mounted** across tab or page switches (hide them, don't unmount).
- **Animations on the UI thread** (Reanimated worklets). Call JS from gestures with `scheduleOnRN`.
- **No duplicate downloads**, no unbounded prefetch, no work for hidden screens.
- **Generation guards** on async work: `const g=++scope.current; … if(g!==scope.current||owner!==getLaunchUserId())
  return;`. Results from a previous account or a closed screen are dropped.

## 5. Checks before you call a board built

Run from `apps/mobile` with the public env vars (`EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY`,
`EXPO_PUBLIC_WEB_URL`):

```
npx tsc --noEmit
node scripts/check-founder-locks.mjs
node scripts/check-motion-alignment.mjs
node scripts/check-syntax.mjs            # includes check-server-functions (live DB)
node scripts/check-expo-go-compat.mjs
node scripts/check-visual-canon.mjs
node --test scripts/board<NN>-*.test.mjs
npx expo export --platform ios --no-bytecode --output-dir .main-ios-export && node scripts/check-main-expo-export.mjs
```

- Also run the whole `scripts/*.test.mjs` suite and compare it with the last known baseline. Only failures that were
  already there are allowed.
- Fix any test your change breaks, including tests that read sources of files you changed. Test harnesses that load
  a file in a VM need stubs for new imports.
- **The board test** (`node:test`) covers three things:
  - the pure logic (routes, parsers, ETA, grouping) with real inputs;
  - a source contract: key texts, the server calls, that the route points to the board, and that the old files are
    deleted;
  - the migration's security lines.
- **Ledger:** append to `docs/operations/NASHES_AFTERGLOW_ENGINEERING_PROGRESS.md`:
  - the board number and source file;
  - what was built, the server changes (applied, tested how);
  - what is **not** done or differs from the board, honestly.
- **Commit:**
  - Use a clear message with the session trailer.
  - Merge `origin/main`, push to `main` and the work branch.
  - Railway rebuilds from `main`. If a push does not trigger a build, reconnect the service source.
- **Acceptance is the Founder's**, on a real iPhone and Android, side by side with the board. Compiling is not
  acceptance.

## 6. Things that went wrong before (don't repeat them)

- A grid component was written but its tiles were never added to the DOM. A small test caught it: test what you
  build.
- A "Coming soon" channel row on Board 20 was replaced by real crew grants, a link token and a web page. The fix
  was to build the backend, not to hide the row.
- Gradients failed the founder-locks check: add the board-defined fade to the exemption list with its CSS class.
- Long friend lists flooded the screen: use the two-row strip.
- Chats "moved into place" on open: use an inverted list plus a cached first paint.
- Two sessions edited the same file: merge `origin/main` often, take theirs for anything outside your board.
- `on` is a reserved word in Postgres; don't use it as an alias. Check SQL against the live database before
  committing.
