# HAUNTED HAUL — Game Design Doc (v0.2)

> Co-op spooky-funny moving company. Your crew gets sent to a **random haunted house**.
> By **day** you loot it and pack the truck. At **night** monsters come for the cursed
> stuff you took, and you barricade the doors **with the furniture you're trying to steal**.
> Survive, get out at dawn, and the loot goes to your showroom, where it earns money while you're away.

One-liner for the thumbnail: **"Move the piano. Don't wake the ghost."**

**v0.2 change:** added the day/night cycle, random job houses, night monsters, and Job Week match servers.
The persistent hub and showroom stay the same.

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

**Haunted Haul is a hybrid:** the *steal-and-carry-home* money loop (proven), plus *co-op day/night survival* (proven retention: 99 Nights, Animal Hospital), plus *physics comedy* (proven clips).

**Golden rule:** hauling is the core. The night exists *because of the loot*. It isn't a separate survival game.
If playtests show people ignoring the haul to "just survive", we've turned into a 99 Nights clone and need to fix it.

---

## 2. Core loop

```
 ┌──────────── LANTERN STREET HUB (persistent, safe) ───────────┐
 │ showroom earns $/sec · upgrades · trade · pick a zone        │
 │ crew up (1–4) → DISPATCH → "Job Week" queue                  │
 └──────────────────────────────┬───────────────────────────────┘
                                ▼  teleport to a private match server
 ┌──────────────────── JOB WEEK (up to 3 days, ~20–25 min) ──────┐
 │  RANDOM HOUSE from the zone's pool (layout, loot, ghosts,     │
 │  and curse level all rolled)                                  │
 │                                                               │
 │  ☀ DAY (~4 min)   loot · carry · pack the truck               │
 │                   ghosts mostly asleep, just mischief         │
 │                   NOISE still matters (wakes them early)      │
 │                                                               │
 │  🌙 NIGHT (~3 min) monsters come out. CURSED LOOT pulls them  │
 │                   in. Barricade with the furniture,           │
 │                   hide, keep lights on, survive till dawn     │
 │                                                               │
 │  🌅 DAWN CHOICE    LEAVE now with the haul                     │
 │                   or STAY another day (bigger haul,           │
 │                   nastier night; night 3 = boss-tier)         │
 └──────────────────────────────┬────────────────────────────────┘
                                ▼  extract (or wipe)
 ┌──────────────────── BACK AT HUB ──────────────────────────────┐
 │ contract payout + antiques → SHOWROOM (earn even offline)     │
 │ crew wiped? keep 50% of the truck (insurance = 100%)          │
 └───────────────────────────────────────────────────────────────┘
```

### Why match servers instead of one shared day/night clock
A shared clock means someone joins at 2am with no gear and dies in 30 seconds. That kills Day-1 retention.
With match servers, **every crew starts their own Job Week at dawn**. The hub stays safe and social, and the danger only happens in your match.
Solo players get matched into crews with **Quick Crew**, or can run solo (smaller houses, softer nights).

### The 4 feelings we're selling
1. **"PIVOT!"**: two people carrying a couch up stairs. Physics comedy that clips well.
2. **"Is that a LEGENDARY?"**: rarity rolls on every antique, glowing outline, the crew screams.
3. **"NOT THE PIANO!"**: the monster is clawing through the door you barricaded with a Mythic piano, and its value is dropping live. Save yourself or save the loot?
4. **"Look at my showroom."**: a flex space other players walk through, the same way people look at each other's bases in Steal a Brainrot.

### Greed is the core decision
- **More cursed loot = more money, but a worse night.** Every cursed or possessed item in the truck or house raises the **Curse level**, which controls how many monsters come and how aggressive they are.
- **Dawn choice:** extract or stay another day. Day 2 and day 3 unlock deeper rooms (attic, basement, secret wing) with better loot, and nights scale up.
- That's the whole tension. It all comes from the hauling, which keeps the haul at the center.

### Carrying (the verb, the thing that has to feel great)
- **Small items** (vase, lamp, painting): one hand. You can still run, but it's noisy.
- **Medium** (chair, TV, chest): two hands, slower, can't open doors (a crewmate does it).
- **Heavy** (couch, piano, wardrobe, grandfather clock): **2-person carry** at full speed, or **1 person + dolly** at half speed (stairs = slow and loud). Solo players are never locked out, just slowed down, and that pushes them toward co-op.
- **Damage:** hitting walls or dropping things knocks value off, shown live as a "−12%" popup. Cheap gags, great clips.
- **Truck packing:** the truck has real volume. You physically stack and rotate items in. Bad packing means leaving loot behind. Truck size is the main upgrade (and a gamepass, see §6).

### Threat, part 1: house ghosts (day, mischief)
- Every house has a **Noise meter**. Running, dropping, bumping and slamming doors fill it. During the day, thresholds wake ghosts early. Annoying, rarely deadly.
- Ghosts have **readable personalities** (each one is a character, each one is merch-able):
  - **Grandma Pearl**: hates when you take her stuff. Teleports items back to their original spot. Harmless but infuriating.
  - **The Butler**: follows rules. If you're "rude" (running indoors) he grabs you.
  - **Lil' Poltergeist**: throws small items at you, knocks over what you're carrying.
  - **The Tenant**: the scary one, deeper zones only. Lights out, chase music, dragging grabs.
- **Grabbed** players get pulled to the attic or basement. The crew can rescue them (co-op moment) or abandon them (also funny). Grabbed players can still spectate and use pings.
- Tone: **spooky-funny, not gore**. Think Luigi's Mansion energy, not Five Nights. Age rating should stay broad (aim for 9+ maturity questionnaire answers: mild fear only).

### Threat, part 2: night monsters (the actual danger)
Monsters aren't house ghosts. They come **from outside** (woods, sewers, fog), drawn by the cursed loot.
**No combat.** Movers don't fight, they survive. That fits the theme and is way cheaper to build than combat AI.

**Night survival toolkit:**
- **Barricades:** drag furniture in front of doors and windows. Monsters damage what's blocking, so **the barricade loses value**. Use the cheap sofa or the Legendary wardrobe? That's the core night decision.
- **Lights:** fuse box and lamps. Most monsters avoid light. Fuses blow, and someone has to go to the basement to fix them.
- **Hiding:** closets, under beds, inside the truck (lockable, but the truck is where the loot is…).
- **Loot shuffle:** monsters go for the *most cursed item*. You can use one as bait, carried to the far side of the house.
- **Rescue:** grabbed players get dragged to a monster nest. Crewmates can free them before dawn.

**Monster roster (each one is a character):**
| Monster | Zone tier | Behavior | Counter |
|---|---|---|---|
| **The Fog Hounds** | 1+ | pack, scratch at windows, weak alone | light, barricade windows |
| **Mr. Longarm** | 2+ | reaches through gaps under doors and in windows to grab loot and players | fully cover gaps, don't stand near doors |
| **The Collector** | 3+ | ignores players, steals the most valuable item and runs | bait it with junk, chase it to the edge |
| **Mama Moth** | 4+ | swarms light sources, breaks them | turn lights *off* (inverted rule) |
| **The Landlord** | night 3 boss | walks through barricades, hunts loudest player | everyone silent, hide until dawn |

Different monsters break different rules, so nights stay fresh across zones.

### Day/night timing
- Day ~4 min, night ~3 min, short dawn screen for the extract/stay vote.
- 3 days max → **~20–25 min sessions**, which matches the 19+ minute benchmark that hits have.
- Night length is the tuning knob: if playtests say "night drags", cut it. A night under 2 min isn't scary, over 4 min gets tedious.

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

**Two place types in one Roblox experience:**
1. **Hub place**: Lantern Street. Persistent, safe, social, 8–12 players.
2. **Job places**: one per zone. Crews teleport in through `TeleportService` reserved servers (1–4 players, or 2 crews for Rival Jobs). Each match loads **one** randomly picked house plus its yard and street, so performance stays good.

Player data (cash, showroom, inventory) lives in DataStores and carries over between places. The truck's contents get written to a **pending haul** on extract and are claimed at the hub. Session locking prevents dupes.

### Hub: **Lantern Street** (8 plots per server, server size 8–12)
```
           [ DISPATCH GATE → Job Week queue → teleport ]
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

### Hollow County: job zones (ordered by progression)
Pick a zone, and **the house is rolled randomly** from that zone's pool. Every Job Week rolls:
- **Layout**: 4–8 handmade layouts per zone at launch, plus room-level variants (rooms swapped, some doors locked).
- **Loot**: which antiques spawn where, rarity, mutations.
- **Curse level**: affects night difficulty. Shown on the job card so crews know what they're getting into.
- **Night modifier** (later): "Blood Moon" (more monsters), "Power Out" (no fuse box), "Thick Fog" (less vision).

Handmade layouts with randomized contents, **not** procedural generation. Procgen houses on Roblox look bad and take forever to build. Randomize the contents, not the walls.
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

Each zone's night roster pulls from the monster table in §2, adding a new monster every couple of zones.

**Outside the house matters at night:** each house has a yard, a driveway (where the truck is parked), and a treeline or street where monsters come from. The truck is a second safe point that can also be lost: if monsters break into it, part of the haul gets "dragged off". Do you leave someone guarding the truck?

---

## 5. Multiplayer, social & PvP

- **Crew**: up to 4. Party invites count toward the **co-play discovery signal**, so make "Invite friend" a giant button after every job.
- **No-chat-first communication**: ping wheel ("Here!", "Help lift!", "Ghost!", "Leave!"), auto-callouts ("Jake found a LEGENDARY"), emotes. Works fully without chat.
- **Showroom visits**: walk into anyone's showroom, give it a 👍. Most-liked showroom of the server gets a gold lantern on their plot for the day.
- **Rival Jobs (opt-in PvP)**: two crews in the same match, in **neighbouring houses on the same street**. By day you can sneak over and **steal from the other crew's truck**. At night, cursed loot pulls monsters, so dumping a cursed item on the rival's porch is a legit (and evil) play. Payout ×2.5. Brings in the Steal-a-Brainrot thrill, but only for people who opt in.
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
| **Generator** (backup power: lights stay on 30s after the fuse blows) | 349 | strong night QoL, doesn't make you invincible |
| **VIP Showroom** (+10 shelves, neon sign, VIP lounge on hub) | 699 | flex |
| **Quiet Boots** (−30% noise) | 199 | cheap first purchase |
| Private Server | 100/mo | standard, also helps co-play signal |

### Developer products (repeatable)
- **Spirit Ticket** (instant self-revive when grabbed): 49. Impulse buy at the moment of pain.
- **Luck Lantern** (+mutation chance for one job, whole crew benefits): 99. **Buying it for the crew is a social flex.**
- **Truck Insurance** (if the crew wipes, keep 100% of the haul instead of 50%): 79. Bought *before* the night, so it's a gamble purchase, not a pay-to-skip.
- **Flare** (scares off all monsters nearby for 20s): 39. Panic-moment impulse buy. Max 1 per night so it can't trivialize nights.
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
| **Weekly** | **Full Moon Saturday**: for 1 hour every Job Week rolls the "Full Moon" night modifier, a limited event monster shows up, and event mutations drop. The hub shows a giant moon and a countdown. *This is our "admin abuse" moment.* Grow a Garden and Steal a Brainrot pulled record CCU from scheduled events. |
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
7. **Drifting into "99 Nights but furniture".** The night is the flashier half, so it'll want to take over. → Every night mechanic has to touch the loot (barricades lose value, monsters target cursed items, the truck can be raided). Track in analytics how much time players spend hauling vs. surviving.
8. **Match servers add infrastructure.** Teleports, reserved servers, cross-place data, and dupe protection on the haul handoff are all places where bugs and exploits live. → Build the hub↔job handoff early and hammer it with tests. Dupes kill economies.
9. **Monster AI is new scope.** → No combat. Use simple state machines (wander → attracted → attack barricade → grab) driven by curse level, noise, and light. Five monsters with one twist each beats one smart monster.
10. **Honest odds:** even well-made games mostly flop on Roblox. This concept stacks proven loops in a combo nobody owns *yet*. That improves the odds, it doesn't guarantee anything. And the combo window is open *now*. If someone ships "moving co-op horror" first, the advantage is gone.

---

## 9. MVP (8–10 weeks), what ships first

- Lantern Street hub with 8 plots, Dispatch plus Job Week queue, Mortimer (sell only)
- Hub → job place teleport with the haul handoff (dupe-safe)
- **1 zone** (Maple Suburbs), **4 house layouts**, randomized loot and curse level
- ~20 antiques, rarity plus 3 mutations (Gilded, Frosted, Cursed)
- **Day/night cycle**, up to 3 days, dawn extract/stay vote
- **1 day ghost** (Grandma Pearl) plus noise meter
- **2 night monsters** (Fog Hounds plus Mr. Longarm), barricades with value damage, fuse box/lights, hiding, rescue
- Carry (small, medium, 2-person heavy, dolly) plus truck packing, 1 truck tier
- Showroom with $/sec and offline cap
- Gamepasses: 2× Cash, Big Truck License, Quiet Boots. Dev products: Spirit Ticket, Truck Insurance
- Ping wheel, Quick Crew

**Build order:** (1) carry feel → (2) truck packing → (3) one house, day only → (4) night plus barricades → (5) hub plus showroom plus teleport → (6) monetization. If step 1 or step 4 isn't fun, stop and fix it before going further.

**Launch gates (my targets, adjust once real data comes in):** D1 ≥ 25%, D7 ≥ 8%, avg session ≥ 18 min, payer conversion ≥ 2%. Under that, iterate on the first 10 minutes before adding content.

### Post-MVP order
1. Zone 2 (stairs, 2-man carry depth), The Collector monster, and Full Moon event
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
