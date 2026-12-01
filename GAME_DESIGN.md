# HAUNTED HAUL — Game Design Doc (v0.1)

> Co-op spooky-funny moving company. You and your crew go into haunted houses at night,
> drag the furniture and antiques out before the ghosts get you, cram it all into your
> truck, and bring the loot home to your showroom, where it earns money while you're away.
> Later on you start catching the ghosts too.

One-liner for the thumbnail: **"Move the piano. Don't wake the ghost."**

---

## 1. Why this game (the research, condensed — Dec 2026)

| Signal | What it means for us |
|---|---|
| #1 game Nov 2026 is **Steal An Egg** (~822K avg CCU); biggest riser is **Throw Food For Animals** (13K → 234K avg). Both = *one physical verb* + collect → generate income → unlock zones. | That loop still prints money. We keep it, but swap the verb for **carrying stuff out of a house**. |
| These hits **die fast** (Grow a Garden 2: 505K → 172K CCU in a month; Dead Rails at 14% of peak). | The money loop gets people in. It doesn't keep them. That needs a second layer. |
| The games that **last** are co-op horror or survival: **99 Nights in the Forest**, **Animal Hospital (Anomaly)** (job by day, anomalies by night, 1M+ CCU, fandom built around a character, "Head Nurse"), **Doors**. | Add co-op tension and **named characters people can make fan content about** (the ghosts). |
| The 2026 discovery update rewards **28-day retention, session quality, spend, and intentional co-play** (joining friends by invite or private server). | The core action has to be better with friends: two-person carries. Sessions should last 20+ minutes (GameAnalytics: hits sit at 19+ minutes, sessions under 6 minutes flop). |
| **Chat needs an age check** worldwide since Jan 2026. Lots of kids can't chat. | Build it for no chat at all: pings, "LIFT!" button, emotes, contextual callouts. |
| **US 18+ DevEx rate is +42%** since June 2026 if all player characters use eligible rigs (R15 or above, never R6). | Use R15 only. It costs nothing and earns more on adult spend. |
| **Clones appear within hours** of something popping, made with AI tools. | Live ops speed plus original characters and lore are the only protection. Plan weekly updates from day 1. |
| Roblox DAU **fell 9% YoY** in Q3 2026, the first decline ever. | It's a fight over a shrinking pie. "Decent" won't cut it. The hook has to show up in a 3-second clip. |

### Ideas I considered and dropped
- **Another "Steal a ___"**: totally saturated. In simulator subgenres the top two games take roughly 80% of the revenue. You'd be clone #400.
- **Sports / racing** ("untapped!" per SEO blogs): weak evidence, very hard networking, and kids already have FIFA/Rocket League.
- **Pure co-op horror**: crowded (Doors, 99 Nights, Animal Hospital, a hundred Backrooms games) and monetizes worse than sims.
- **High-fidelity 18+ game for the DevEx boost**: adults are a small slice of the audience and it needs AAA-ish art. Not a solo or small-team play.

**Haunted Haul is a hybrid:** the *steal-and-carry-home* money loop (proven), plus *co-op night-shift horror* (proven retention), plus *physics comedy* (proven clips).

---

## 2. Core loop

```
 ┌─────────────── DEPOT (your plot) ───────────────┐
 │  pick contract → crew up → hop in truck         │
 └────────────────────────┬────────────────────────┘
                          ▼
 ┌──────────────── THE JOB (8–12 min) ─────────────┐
 │ enter dark house → find CONTRACT items (must)   │
 │ + loot ANTIQUES (optional, rarity-rolled)       │
 │ carry / 2-man carry / dolly → pack the TRUCK    │
 │ NOISE wakes ghosts · DAWN TIMER ticks down      │
 │ grabbed crewmates get dragged to the ATTIC →    │
 │ rescue them or leave them                       │
 └────────────────────────┬────────────────────────┘
                          ▼
 ┌──────────── BACK AT DEPOT ──────────────────────┐
 │ contract payout  +  antiques → SHOWROOM shelves │
 │ antiques generate $/sec (even offline, capped)  │
 │ spend $ → bigger truck, tools, shelves, zones   │
 └─────────────────────────────────────────────────┘
```

### The 3 feelings we're selling
1. **"PIVOT!"**: two people carrying a couch up stairs while a ghost wakes up. Physics comedy that clips well.
2. **"Is that a LEGENDARY?"**: rarity rolls on every antique, glowing outline, the crew screams.
3. **"Look at my showroom."**: a flex space other players walk through, the same way people look at each other's bases in Steal a Brainrot.

### Carrying (the verb, the thing that has to feel great)
- **Small items** (vase, lamp, painting): one hand. You can still run, but it's noisy.
- **Medium** (chair, TV, chest): two hands, slower, can't open doors (a crewmate does it).
- **Heavy** (couch, piano, wardrobe, grandfather clock): **2-person carry** at full speed, or **1 person + dolly** at half speed (stairs = slow and loud). Solo players are never locked out, just slowed down, and that pushes them toward co-op.
- **Damage:** hitting walls or dropping things knocks value off, shown live as a "−12%" popup. Cheap gags, great clips.
- **Truck packing:** the truck has real volume. You physically stack and rotate items in. Bad packing means leaving loot behind. Truck size is the main upgrade (and a gamepass, see §6).

### Threat: ghosts
- Every house has a **Noise meter**. Running, dropping, bumping and slamming doors fill it. Thresholds wake ghosts up.
- Ghosts have **readable personalities** (each one is a character, each one is merch-able):
  - **Grandma Pearl**: hates when you take her stuff. Teleports items back to their original spot. Harmless but infuriating.
  - **The Butler**: follows rules. If you're "rude" (running indoors) he grabs you.
  - **Lil' Poltergeist**: throws small items at you, knocks over what you're carrying.
  - **The Tenant**: the scary one, deeper zones only. Lights out, chase music, dragging grabs.
- **Grabbed** players get pulled to the attic or basement. The crew can rescue them (co-op moment) or abandon them (also funny). Grabbed players can still spectate and use pings.
- **Dawn timer**: the job ends at sunrise. Late-game houses want more than one trip, so you're making greed-vs-safety calls.
- Tone: **spooky-funny, not gore**. Think Luigi's Mansion energy, not Five Nights. Age rating should stay broad (aim for 9+ maturity questionnaire answers: mild fear only).

### Ghost catching (midgame → endgame, the "collectible characters" layer)
- Unlocks around hour 3. Vacuum tool, salt lines, ghost jar.
- Caught ghosts go into **jars in your showroom**. They earn far more than antiques but have side effects: Lil' Poltergeist randomly knocks your shelves over, Grandma Pearl "tidies" (shuffles) your display.
- **Ghost Index** = the collection book (same pull as the brainrot index or Throw Food's animal index).
- This is where the "brainrot-style collectible character" pull lives, except the characters are ours, with names, voices and personalities. That's what makes fan content possible.

---

## 3. Progression & economy

### Rarity (antiques)
Common → Uncommon → Rare → Epic → Legendary → Mythic

### Mutations (rolled on top of rarity, stack income multipliers)
| Mutation | Look | Income mult |
|---|---|---|
| Dusty | grey film | ×0.8 (lol) |
| Gilded | gold trim | ×2 |
| Frosted | ice + breath fog | ×3 |
| Cursed | purple drip, whispers | ×5, sometimes wakes a mini-ghost in your showroom |
| Possessed | moves on its own | ×10, must be "tamed" by a jar upgrade |
| Event mutations | e.g. *Pumpkin*, *Snowbound*, *Blood Moon* | limited-time, ×4–×8 |

### Upgrade tracks
1. **Truck**: capacity (Van → Box Truck → Semi → "Ghost Freight"), engine (drive speed), suspension (fewer damage ticks).
2. **Gear**: dolly → powered dolly → anti-grav sled; flashlight → UV lamp (reveals hidden antiques); quiet boots.
3. **Showroom**: shelf slots, display tiers (pedestal = ×1.2), offline-earnings cap.
4. **Crew Rank**: XP gate for zones. Keeps people from skipping content with money alone.

### Zone gates (map progression, like Throw Food's Throw Power gates)
Each zone needs **Truck Tier + Crew Rank**. See §4.

### Offline earnings
Showroom keeps earning while you're offline, capped (base 2h, upgradeable to 8h; gamepass 24h). The cap pulls people back the next day. **Day-1 → Day-2 retention lever #1.**

---

## 4. Map

Single place file. The house interiors are **separate rooms placed far from the hub** (under the map or in the sky). Walking through a front door teleports you there. This keeps everyone in one server (social, PvP-able) without loading 10 mansions at once.

### Hub: **Lantern Street** (8 plots per server, server size 8–12)
```
                [ BRIDGE → HOLLOW COUNTY (job zones) ]
                              ║
  ┌──────┐ ┌──────┐ ┌──────┐  ║  ┌──────┐ ┌──────┐ ┌──────┐
  │PLOT 1│ │PLOT 2│ │PLOT 3│  ║  │PLOT 4│ │PLOT 5│ │PLOT 6│
  └──────┘ └──────┘ └──────┘  ║  └──────┘ └──────┘ └──────┘
  ════════════ LANTERN STREET (main road, foggy, streetlamps) ═══════════
     [DISPATCH OFFICE]   [MORTIMER'S PAWN]   [FOUNTAIN + LEADERBOARDS]
     job board +          sell / appraise,     daily-stat boards,
     Quick Crew queue     lore NPC             event clock
  ┌──────┐ ┌──────┐                              [GARAGE SHOP]  [TAILOR]
  │PLOT 7│ │PLOT 8│                              truck parts     cosmetics
  └──────┘ └──────┘
```
- **Your plot**: garage (truck), **showroom** (glass front, so walkers-by see your best stuff), office (contracts, upgrades), ghost-jar wing (unlocked later).
- **Dispatch Office**: contract board with 3 rotating contracts per zone, plus **Quick Crew**, which matches solo players into a crew. *Critical for solo joiners.*
- **Mortimer**: creepy-friendly pawn shop owner. Appraises, buys, drops lore. He's the face of the game: put him on the thumbnail.
- Night sky with a giant moon. The moon phase is the visible **event clock** (Full Moon = weekly event).

### Hollow County: zones (ordered by progression)
| # | Zone | House flavor | New mechanic it teaches |
|---|---|---|---|
| 1 | **Maple Suburbs** | cozy split-levels | carrying, noise, Grandma Pearl |
| 2 | **Old Town Walk-ups** | 4-story apartments | **stairs & elevator** (2-man carry is king) |
| 3 | **Corn Row Farm** | farmhouse + barn | outdoor carry, scarecrow ghost, mud slows you down |
| 4 | **Saltcliff Lighthouse** | spiral stairs, wind | wind gusts push light items around |
| 5 | **Ravensworth Manor** | huge Victorian | multi-trip jobs, The Butler, secret rooms |
| 6 | **Hotel Vacancy** | 6-floor hotel | split-up co-op: crew covers several floors at once |
| 7 | **Museum After Dark** | exhibits | lasers + ghosts, Mythic-heavy loot |
| 8 | **Sunken Galleon** | underwater wreck | oxygen + buoyancy carrying |
| 9 | **The Other Side** | ghost dimension | everything floats, the house rearranges itself; endgame |

Each zone has 3–5 house layouts with randomized furniture, loot rolls and ghost spawns, so runs don't get solved.

---

## 5. Multiplayer, social & PvP

- **Crew**: up to 4. Party invites count toward the **co-play discovery signal**, so make "Invite friend" a giant button after every job.
- **No-chat-first communication**: ping wheel ("Here!", "Help lift!", "Ghost!", "Leave!"), auto-callouts ("Jake found a LEGENDARY"), emotes. Works fully without chat.
- **Showroom visits**: walk into anyone's showroom, give it a 👍. Most-liked showroom of the server gets a gold lantern on their plot for the day.
- **Rival Contracts (opt-in PvP)**: two crews get the same mansion. You can **steal items off the other crew's truck** before it leaves. The payout is ×2.5. This brings in the Steal-a-Brainrot thrill but only for people who opt in, so casual players don't rage-quit.
- **Trading** of antiques and ghosts (after Crew Rank 10 plus account age, to slow down scam alts).

---

## 6. Monetization

Principles: **speed up, never lock out**. Everything bought can be earned (except cosmetics). Turn on **Regional Pricing** for all items (Roblox reports +17% to +52% spend in MX/BR/PH). Use **R15 only** for the US 18+ DevEx boost.

### Gamepasses (one-time)
| Pass | Price (R$) | Why it sells |
|---|---|---|
| **Big Truck License** (+50% truck capacity) | 399 | the core pain point, visible to friends |
| **2× Cash** | 499 | classic, top seller in every sim |
| **Night Owl** (offline earnings cap 24h) | 299 | retention and monetization in one |
| **Ghost Radar** (shows ghost locations on HUD) | 249 | reduces frustration, doesn't break the game |
| **VIP Showroom** (+10 shelves, neon sign, VIP lounge on hub) | 699 | flex |
| **Quiet Boots** (−30% noise) | 199 | cheap first purchase |
| Private Server | 100/mo | standard, also helps co-play signal |

### Developer products (repeatable)
- **Spirit Ticket** (instant self-revive when grabbed): 49. Impulse buy at the moment of pain.
- **Luck Lantern** (+mutation chance for one job, whole crew benefits): 99. **Buying it for the crew is a social flex.**
- **Dawn Delay** (+2 min on the job timer): 79.
- **Cash packs**: tiered.
- **Event boosts** during Full Moon weekends.
- Any **paid random item** (e.g. "Mystery Crate"): must disclose odds before purchase (Roblox policy). Check regional loot-box rules. I'd keep paid randomness light. It isn't worth the policy risk.

### Season pass: "Moving Season" (every 4–6 weeks)
Free and premium tracks (~399 R$). Premium track gets exclusive truck skins, a seasonal ghost, an exclusive mutation shelf. Daily and weekly contract challenges feed it.

### Rewarded video (Roblox native only, opt-in)
"Watch an ad: double this job's payout" after a job, and "Watch: +1h offline cap". Use only Roblox's native Rewarded Video. Independent ad setups aren't allowed anymore.

### Cosmetics
Uniforms, truck paints and decals, flashlight colors, dolly skins, carry emotes ("victory couch lift"). Steady, low-guilt revenue.

---

## 7. Retention calendar

| Cadence | Hook |
|---|---|
| **Daily** | 3 daily contracts, login streak (day 7 = guaranteed Epic), offline-earnings cap |
| **Weekly** | **Full Moon Saturday**: 1-hour server-wide event, every house +1 tier, a limited ghost spawns, event mutation. *This is our "admin abuse" moment.* Grow a Garden and Steal a Brainrot pulled record CCU from scheduled events. |
| **Every 1–2 weeks** | content update: new house layout, ghost, or antique set. **Weekly updates are non-negotiable on Roblox in 2026.** |
| **Monthly** | new zone or major mechanic, season pass rollover |
| **Seasonal** | Halloween (obviously our Super Bowl), Winter "Frostbound", etc. |

---

## 8. Brutally honest risks (and what to do about them)

1. **Networked physics carrying is the #1 technical risk.** Roblox physics plus several players plus exploiters flinging items equals pain. → Don't use free physics for carried objects. Weld the carried item to an invisible carry rig that the server owns. Clients send input and the server moves the rig (AlignPosition/AlignOrientation). Free physics only for *dropped* items, and those snap to "settled" after 2s. Prototype THIS first, before any art. If carrying doesn't feel good in week 2, the whole game is dead.
2. **Scope is big.** 9 zones plus ghost catching plus PvP is a 6–12 month game for a small team. → MVP is ruthless (see §9).
3. **Co-op games punish solo joiners.** → Dolly makes solo viable, Quick Crew matchmaking, solo contracts with smaller houses.
4. **It *will* get cloned within days if it hits.** → The protection is Mortimer, the named ghosts, the lore, and weekly updates. Clones can copy mechanics, they can't copy a fandom or update speed.
5. **Horror-lite with a kid audience** risks the maturity rating. → Keep it funny-spooky, answer the maturity questionnaire honestly, no blood or gore.
6. **Discovery is brutal for new games.** Home recommendations need data you don't have yet. → Budget for Roblox Sponsored ads at launch, and seed short-form clips (TikTok/Shorts: physics fails plus jumpscares are perfect for this). The co-play signal helps a co-op game more than a solo one.
7. **Honest odds:** even well-made games mostly flop on Roblox. This concept stacks proven loops in a combo nobody owns *yet*. That improves the odds, it doesn't guarantee anything. And the combo window is open *now*. If someone ships "moving co-op horror" first, the advantage is gone.

---

## 9. MVP (6–8 weeks), what ships first

- Lantern Street hub with 8 plots, Dispatch, Mortimer (sell only)
- **1 zone** (Maple Suburbs), **3 house layouts**
- ~20 antiques, rarity plus 3 mutations (Gilded, Frosted, Cursed)
- **1 ghost** (Grandma Pearl) plus noise meter plus dawn timer plus grab/rescue
- Carry (small, medium, 2-person heavy, dolly) plus truck packing, 1 truck tier
- Showroom with $/sec and offline cap
- Gamepasses: 2× Cash, Big Truck License, Quiet Boots. Dev product: Spirit Ticket
- Ping wheel, Quick Crew

**Launch gates (my targets, adjust once real data comes in):** D1 ≥ 25%, D7 ≥ 8%, avg session ≥ 18 min, payer conversion ≥ 2%. Under that, iterate on the first 10 minutes before adding content.

### Post-MVP order
1. Zone 2 (stairs, 2-man carry depth) and Full Moon event
2. Ghost catching and Ghost Index
3. Season pass
4. Rival Contracts (PvP)
5. Zones 3+ on a ~monthly cadence

---

## 10. Sources
- RoStats Nov 2026 chart: https://rostats.io/charts/2026-11
- Top Roblox games Nov 2026: https://geeiq.com/resources/blog/top-roblox-games
- Throw Food For Animals stats: https://www.rolimons.com/game/120219252362013
- Steal an Egg loop: https://games.gg/roblox/guides/steal-an-egg-beginner-guide/
- Animal Hospital 1.2M CCU: https://www.gosugamers.net/entertainment/news/78773-roblox-animal-hospital-hits-1.2-million-ccu-with-major-update-featuring-new-character-and-items
- 99 Nights retention: https://www.pcgamer.com/games/survival-crafting/with-a-peak-player-count-of-14-2-million-99-nights-in-the-forest-has-an-audience-other-multiplayer-games-would-kill-for-to-find-these-behemoth-playerbases-you-need-to-be-on-a-platform-like-roblox/
- Discovery 2026: https://about.roblox.com/newsroom/2026/06/optimizing-discovery-great-games-reach-millions-players-roblox
- Co-play signal: https://devforum.roblox.com/t/boost-your-discovery-by-building-games-people-want-to-play/4779042
- US 18+ DevEx rate: https://devforum.roblox.com/t/introducing-the-us-18-devex-rate-earn-42-more-on-spend-from-18-us-players/4607091
- Chat age checks: https://techcrunch.com/2026/01/07/roblox-now-requires-all-users-globally-to-complete-age-checks-to-access-chat/
- Regional pricing: https://about.roblox.com/newsroom/2025/04/roblox-launches-regional-pricing-for-in-experience-items
- Rewarded video: https://about.roblox.com/newsroom/2026/01/roblox-expands-advertising-platform
- Clone wave: https://gaminghq.eu/2026/10/18/indie-developers-roblox-copycat-games/
- Roblox DAU decline Q3 2026: https://www.ggrecon.com/articles/roblox-daily-players-fall-q3-2026/
- GaG2 drop: https://studiokrew.com/blog/?p=1953
- Session length benchmarks: https://www.gameanalytics.com/cn/reports/2025-roblox-report
