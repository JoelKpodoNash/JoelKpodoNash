# The Nashling Atelier — playbook for Nashlings, NASHES Plus, On-Demand, payments, NNI/NDI and Side Plans

**Founder lock: 4 December 2026. Applies to all agents** (Claude, Codex, ChatGPT, Grok and every future maintainer).

The Founder gave seven blueprints and asked for them to be locked in the repo. This playbook is the short version: what is decided, what to build first, and what still needs a Founder decision.

The blueprints are **approved product direction, not live features**. Nothing in them is shipped until it is built, tested, approved and released through the normal gates. Nothing here authorises spending, store products, production migrations or releases.

## The seven locked blueprints

The originals are in [`docs/founder/blueprints-20261204/`](blueprints-20261204/). Each PDF has a plain-text copy (`.txt`) next to it so agents can read it. **Read the full blueprint before working in its area.**

| Blueprint | Covers |
|---|---|
| [Nashlings Development Blueprint](blueprints-20261204/NASHES_Nashlings_Development_Blueprint_Updated.pdf) ([text](blueprints-20261204/NASHES_Nashlings_Development_Blueprint_Updated.txt)) | 100 characters from art to living 3D: Blender, rigging, animation, wardrobe, app modules, where Nashlings appear, motion rules, data, phases |
| [Nashling Studio Blueprint v4](blueprints-20261204/NASHES_Nashling_Studio_Blueprint_v4.pdf) ([text](blueprints-20261204/NASHES_Nashling_Studio_Blueprint_v4.txt)) | The Studio: catalogue counts, male/female catalogues, editor order, preview vs equip, saving and portraits, implementation gates |
| [NASHES Plus Subscription Blueprint](blueprints-20261204/NASHES_Plus_Subscription_Blueprint.pdf) ([text](blueprints-20261204/NASHES_Plus_Subscription_Blueprint.txt)) | The one paid plan and its eight pillars; what stays free |
| [NASHES On-Demand Blueprint](blueprints-20261204/NASHES_On_Demand_Blueprint.pdf) ([text](blueprints-20261204/NASHES_On_Demand_Blueprint.txt)) | One-off purchases: Exclusive Digital Collectibles and Gifting only |
| [Payment & Billing Architecture v2](blueprints-20261204/NASHES_Payment_Billing_Architecture_v2.pdf) ([text](blueprints-20261204/NASHES_Payment_Billing_Architecture_v2.txt)) | StoreKit 2, Google Play Billing, Paystack/Stripe, server entitlements, ledger, refunds, security |
| [NNI / NDI Architecture v2](blueprints-20261204/NASHES_NNI_NDI_Architecture_v2.pdf) ([text](blueprints-20261204/NASHES_NNI_NDI_Architecture_v2.txt)) | Free deterministic NNI vs Plus-only agentic NDI |
| [Side Plans Blueprint v2](blueprints-20261204/NASHES_Side_Plans_Blueprint_v2.pdf) ([text](blueprints-20261204/NASHES_Side_Plans_Blueprint_v2.txt)) | The Plus occasion workspace: tables, privacy, phases and gates |

## The locks

1. **One paid plan.** NASHES Plus costs **USD 10.99 a month**. There is one tier: no AI credits, token packs, top-ups or extra AI tiers. Every consumer AI feature belongs to Plus.
2. **The eight Plus pillars:**
   - NDI (NASHES Deep Intelligence)
   - Personal Financial Insights
   - Advanced Personalisation and Nashling Studio
   - Side Plans
   - Photo Memory
   - Exclusive Savings, Rewards and Experiences
   - Advanced Afterglow
   - Social Experiences
3. **The free foundation never shrinks.** These stay free:
   - NNI budget fit
   - venue search and filters
   - NashIt
   - ordinary solo and group planning
   - voting
   - messaging and calls
   - standard memories
   - a complete basic Nashling identity (all 100 base characters, body and skin)

   Plus adds value; it never takes away what works today.
4. **On-Demand has two categories only:** Exclusive Digital Collectibles and NASHES Gifting.
   - Minimum purchase is GHS 20.
   - No recurring On-Demand charges.
   - Nothing is sold that Plus already includes; no double charging.
   - Purchased collectibles stay on the account permanently, except for a legitimate refund, chargeback or fraud reversal.
5. **Payments:**
   - Digital purchases inside the app (Plus, digital Nashlings, outfits, digital gifts) use **Apple StoreKit 2** and **Google Play Billing**.
   - Web and physical purchases use **Paystack** (Stripe only if eligible), with MTN MoMo and cards.
   - **No Hubtel.**
   - The server grants every entitlement, and only after a verified receipt or signed webhook. Events are deduplicated, and there is an immutable ledger.
   - Never store card or MoMo details.
6. **NNI and NDI:**
   - **NNI** is free and deterministic. It does the arithmetic and budget fit.
   - **NDI** is the Plus-only conversational and agentic mini-app. It covers lifestyle, venues, budgets and planning only.
   - NDI uses NNI for numbers. It confirms before any purchase or reservation and never claims success without evidence. Concierge is folded into NDI.
   - In a group, NDI never overrides votes and never acts as a member.
   - AI routing follows CLAUDE.md: OpenAI first, Anthropic as fallback, through `supabase/functions/_shared/ai-router.ts`.
7. **Side Plans** is a Plus-exclusive workspace for occasions (birthdays, graduations, proposals, trips and more). It has its own tables, row-level security on every plan table, and the Plus check enforced on the server. It never holds money. Orders happen only through verified integrations, with the user's confirmation.
8. **Nashlings matter.** They are NASHES's living identity: a still portrait every day, and the same character comes alive at meaningful moments.
   - Animations are bounded and fire only on real confirmed events (accepted, everyone confirmed, arrived, completed, incoming call).
   - They never block a plan, message or call. They respect Reduce Motion and never replay on refresh.
   - Location is never shown without consent.
9. **Entitlement after Plus ends:**
   - Subscription-only items become inactive, but saved looks are kept so they can come back.
   - Seasonal items already granted and purchased collectibles stay unlocked.

## Nashling Studio: 2D now, 3D later (Founder, 4 Dec 2026)

- **Where:** a dedicated Studio in Settings, one tap from the **You** page.
- **First build: 2D.** It uses the existing Nashling art, the 100 base identities. Characters are shown by the account's category (male or female), following the blueprint's catalogue rules.
- **The Studio's order:** Character → Body → Skin → Face → Hair → Wardrobe → Accessories → Animation → Collections.
  - It has undo/redo, reset and save/cancel.
  - Changes preview locally and are saved only on Save.
  - Locked items can be previewed but not equipped. The server refuses a locked or wrong-catalogue equip.
  - Saving makes a new portrait. If that fails, the old portrait stays and it retries.
- **Data, on the server:** `user_nashling` (character, appearance version, equipped items, signature clip, portrait) and `user_asset_grants` (asset, source, granted at, usage policy).
- **The 2D Studio is designed first** as boards for the Founder's approval. It is built only after approval, following the board build playbook.
- **3D comes later**, as a separate project:
  - interactive 3D only in focused views (Studio, full profile)
  - static portraits everywhere else
  - versioned GLB assets from R2 storage, cached, with a static fallback

## Later work: Blender rigging and hand animation (recorded, not started)

The Founder plans to animate the Nashlings by hand in Blender, and agents may help with mesh, rigging and animation. This is **later work**, done in the blueprint's order:

1. **Phase 0, audit:** a manifest of all 100 characters (ID, references, palette, body family, rights).
2. **Phase 1, proof of concept:** one pilot character and one contrasting body type.
   - Model or clean the mesh, retopologise, UV-map, then rig with **Rigify** (export only the deform skeleton).
   - Add **shape keys** for blink, smile, frown, surprise, brow raise and mouth open.
   - Make the 12-clip starter library: idle breathing, blink, wave, nod, laugh, happy jump, clap, dance, thinking, sad, surprised, goodbye.
   - Export a versioned **GLB** and test it on an iPhone 11 Pro and a mid-range Android.
3. **Phase 2, vertical slice**, then **Phase 3, catalogue rollout**, then **Phase 4, expansion**.
4. **Release gate** checks real devices, entitlement enforcement, recipient playback, offline fallback and Reduce Motion.

Keep editable `.blend` masters apart from runtime assets. Never overwrite the existing art. AI-made meshes (Meshy, Tripo) are drafts until checked for licence, likeness and geometry.

## Order of work

1. Design the 2D Studio boards (and the room-settings boards the Founder asked for) and get approval.
2. Build the 2D Studio for free features first:
   - base identities, body, skin and the existing outfits
   - `user_nashling` saved on the server
3. Billing foundation:
   - entitlements table, server verification and store products set up
   - **only with the Founder's OK**: these need a native build, store setup and accounts
4. Plus pillars, one at a time. Each gets its own approved boards and a server-side Plus check.
5. On-Demand collectibles and Gifting come after billing works.
6. 3D Nashlings and Blender pipeline, per the phases above.

## Open Founder decisions

These are recorded so no one invents an answer:

- the free animation allowance
- individual On-Demand prices
- the final catalogue counts and the 60/40 fashion split, after an asset audit
- whether invitees without Plus can collaborate on a Side Plan
- Gift Plus mechanics under store policy
- the 3D renderer choice, after the Phase 1 proof

## Where this is referenced

AGENTS.md and CLAUDE.md both carry the **FOUNDER LOCK — 4 DEC 2026: The Nashling Atelier** notice pointing here. Earlier Plus AI routing notes are in [NASHES_PLUS_AI_ROUTING_20261127.md](NASHES_PLUS_AI_ROUTING_20261127.md), and the AI-provider change of 3 Dec 2026 in CLAUDE.md overrides any provider named there.
