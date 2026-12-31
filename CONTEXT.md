# Battle Balls — context prompt for Claude

Copy everything below the line into Claude to continue development.

---

You are helping me develop **Battle Balls** (renamed from Orb of Ages on 30 Dec 2026), a single-file HTML turn-based arena game inspired by the mobile game *Ball of Ages*, but with different mechanics that I specified. Work on the existing code; do not redesign it from scratch.

> **Status 30 Dec 2026:** the three-hero game is live on main. Later the same day: one owner per skill and weapon, and a new shop (see below).

## Multiplayer, hero select, settings (30 Dec 2026)

- **Hero select:** New run (and restart) offers 3 characters at a time, three picks, no duplicates across offers; sprite, name, passive name + description on each card (`heroSelect`). Starting weapons stay slot-based (Super Mushroom/Vibranium Shield/Master Sword). Continue bypasses selection; `?auto`/bot hooks bypass too.
- **Settings** (`SET`, stored `orb.settings`): game speed x1/x2/x3 and screen shake Off/Low/Normal/High, from start screen and pause menu. Shot velocity `BAL.v0` raised 1100 to 1320; collisions with impact over 520 shake scaled by impact (respecting the shake setting).
- **Multiplayer** (`MP` block, rebuilt 31 Dec 2026): Firebase RTDB rooms at `battleRooms/{code}` in Joshua's battle-balls-df190 project (compat SDK). Co-op or versus, up to 8 players plus a TV. Join with a 5-character code, a QR code or `?room=CODE`.
  - **Two ways to host:** *I play here* (the host's device runs the game and has a seat) or *TV screen* (`MP.tv`: runs and shows the game, holds no orb, everyone plays on their own phone; any player can start or restart). In a TV room only the TV makes sound.
  - **Who does what:** `mpDeal` deals orbs. With more players than orbs they share one and take turns (`assign[k]` is a list). Each hero is picked by the player who holds it; shop picks and the fight choice go round the heroes' players (`mpChooser`). Everyone sees the same shop with the picker's open card; only the picker can press (`mpCan`, `mpDress`). Turn limit 30s/60s/Off: when it runs out the computer shoots, or the pick passes on.
  - **Sync:** the host publishes a full picture (`key`) at the start of each turn and shop step, then only the difference from it (`snap`, `dif`/`und`), so a lost update never matters. `mpState` sends every field of `G` except those in `MP_LOCAL`, and every field of every orb, block and shot, so new skills and new `G` fields need no network code. Orb references travel as `{$:id}`, stone as `{$:-1}`. Never put functions, Sets or Maps in state that must survive a turn. Guests play updates back on the host's clock through a short queue (`mpTake`, `mpGuestStep`). Effects go through `mpFx`: wrap any new effect function there. The shooter's aim is shown live on all screens (`aim`), and a shot carries the blade angles the player saw, so delay costs no hits.
  - **Drops and refreshes:** the seat id is in sessionStorage (refresh goes straight back in) and localStorage (Rejoin button, 3 hours). `conns` plus a 5 s `beats` tick tell who is here. A dropped player's orb waits 15 s, then a team-mate or the computer plays it until they return; the seat is given up after 5 minutes or on Leave.
  - **The host can go too:** every device holds the last `key`. If the host is gone 9 s (about 20 s when its screen froze) the longest-seated player takes over from the start of that turn (`mpWatchHost`, `mpResume`); leaving on purpose hands over at once. `lead` = {id, e}; the epoch `e` goes up with each change and anything older is ignored, so a returning host becomes a guest.
  - Guests act through `mpSend` (shot, hero, buy, skip, reroll, relic, lock, fight, begin, again); `mpIntent` checks player, turn and step. Wrap any new shop action with `mpAsk`. In a room, reading a card never pauses; the host has Pause for everyone. A hidden host tab keeps running from a worker timer. Multiplayer never touches the saved solo run.
  - Testing: `?emu=9000` on localhost uses the official Firebase emulator. Not tested on real phones or a real TV.
- **Text and layout (30 Dec 2026):** one scale for everything. Sizes are in rem, where 1rem is 10 design px, and `html{font-size}` grows with the window (design box about 390x660 upright, 1040x660 wide). Never use px for text. Type steps are `--t1` to `--t4`; nothing below 12.5 design px. Wide windows (`min-aspect-ratio:5/4`) put the arena on the left and turn order and heroes on the right, and split the shop and fusions into two columns. Arena numbers use the 5x7 bitmap font in `glyphs5`. Every screen must fit without scrolling from 360x640 to 1920x1080; only a filled archive scrolls. Rules live in How to play; speed, shake and sound in Settings.

## Enemies (30 Dec 2026)

12 minion sprites (slime/goblin/skeleton/imp/mushroom/bat/spider/golem/ghost/orc/mimic/robot) for regular enemies, tank=golem/orc, dasher=imp/bat; bosses reskinned to iconic villains Frieza/Madara/Sukuna/Sephiroth (original Clock Tyrant/Gravity King/Domain Lord/Rubber Emperor removed at Joshua's instruction, mechanics kept). Sprites ICONS.enemies, sphere-bounds sizing like heroes.

## Characters (30 Dec 2026)

Barrier sources are tracked (`e.shieldSrc`): only the Infinity/Unlimited Void skills stun the attacker, pop the Infinity icon and recharge (`shieldCd`); Quen (Geralt, on tag), Master Chief's wave barrier, Helping Hand and team shields are one-shot blocks that float their own name (QUEN BLOCK) and do not recharge — do not route them through Infinity.
32 player-only characters (original 16: Goku, Naruto, Luffy, Gojo, Tanjiro, Mario, Link, Pikachu, Sonic, Kirby, Master Chief, Kratos, Ichigo, Josuke, Denji, Geralt; added 31 Dec 2026: Netero, Hisoka, Albedo, Raiden Shogun, Killua, Saitama, Aang, Shrek, SpongeBob, Guts, Gandalf, Lara Croft, Frieren, Edward Elric, Totoro, Power — indices 16-31 in that order), squat pixel sprites sliced/keyed from a generated 4x4 magenta sheet, embedded as ICONS.chars. Three distinct random characters per run; character name replaces weapon name on hero bars; character skill (Passive) shown before weapon skill; sprite drawn in arena and turn-order/loot tabs. Effects are hooks keyed by hero.char index in CHARS order.

## Names are unique, skills can be shared (30 Dec 2026)

Josh: heroes may hold the same skill or weapon; what he disliked was duplicated **names** (Gojo's passive was called Infinity, like the loot skill; Ichigo's Getsuga, like Getsuga Tenshō). Never give two skills, passives, weapons, relics or bosses the same name. The two parts of a fusion are closed only to the hero who fused them (`spentBy`, `canGive`).

Character passives: Gojo is Six Eyes (skills need 1 fewer), Kirby fires a skill of the enemy he finishes (`inhale`), Kratos heals on crashes below 40% health, Ichigo has +15% weapon crit.

## Relics and level bonuses (30 Dec 2026)

- **Relics** (`RELICS`, 51 since 31 Dec 2026, see "Relic row"): team-wide, one of each per run, never level. Stat boosts, regen and conditional buffs. Beating a boss gives a free choice of 1 of 3 (`G.relicPick`, `showRelics`); otherwise a relic can be the third shop card (`BAL.relicChance`, price `BAL.relic`). All damage relics live in `relicMul`; other hooks test `has(id)`. Icons are in `RELIC_IMG`.
- **Fused upgrades:** the Fusions screen sells levels for an owned fusion (`upgradeFused`, `upPrice` = 30 + 20 per level). It does not use up a pick. Two heroes may own the same fusion.
- **Level bonuses** (`PERKS`, `perksOf`, `firePerks`): at level 5 and 10 a skill gains a new effect. Each fusion has its own pair, every other loot skill gets the pair for its kind (1 fewer to charge or 1 turn less CD, then goes off twice; passives block the first hit, then act earlier). Fusions also get a shorter CD from level 15. Heroes only, and weapon skills have none. A new fusion needs a `PERKS` entry.

## Set bonuses removed (30 Dec 2026)

Category set bonuses and their UI are gone at Joshua's request — do not re-add. `setOn` always returns false.

## Files

- Repository: `joshzylow/Battle-Balls` (GitHub Pages target)
- `index.html` — the whole game, self-contained (~260 KB). All art is pixel art embedded as base64 PNG in the single `const ICONS={...}` line, and the pixel fonts are embedded too. This is the file that gets pushed and played.
- Any older local `index-src.html` / `icons.json` (painted 2.5 MB art) is out of date. Start from the `index.html` in this repo. The painted originals are in git history at commit b857e8b.
- `ICONS` keys: `skills` (52, 36x36), `themed` (18 weapon cards, 44x44), `themedSprites` (18 arena weapons: held and aimed ones 44x20 pointing RIGHT, hover and thrown ones 26x26 upright). Optional keys that replace the code-drawn versions when present: `orbs` {player, normal, dasher, tank, elite}, `floors` {open, posts, bumpers, ring, spikes} (336x401), `fusions` (17, 36x36, currently split halves of the two parents; replace with real icons).
- `ICONS.fx` = sprite-strip effects, optional: `{name:{src,n}}`, a horizontal strip of `n` square frames. Names: rasengan, standrush, gravity, portalblue, portalorange, phoenix, susanoo, purple, fire, tnt, web, domain, void (loops), blackflash, explosion, letitgo, sandworm (play once), twister, firestorm, pellet, blueshell (loops). Without a strip the drawn version shows. Tier-1 strips embedded 30 Dec 2026, replaced same day with v4 (Joshua approved contact sheet): explosion, blackflash, domain, void, susanoo, phoenix, dragon, standrush, goldenbaby, sandworm — 6 frames x 128px, themed to source (Dracarys = black/red ASOIAF dragon) and drawn in the squat hero-sprite style, whole character inside every frame with nothing cut off at the edges (v3 dragon was truncated; v4 regenerated it whole, and phoenix is bird-only, anchored high/small so it rises above the hero instead of superimposing over them; stray neighbour fragments removed from explosion/domain/void). Palette-quantized to 64 colours (~10-24 KB each, ~144 KB raw / ~192 KB base64 total; domain/void/susanoo alpha-scaled translucent as v1). Generated on magenta sheets and keyed/chopped like the hero sprites; strips + contact sheet in `art-audit/fx/tier1-v4/` locally (v1 in `tier1/`, v3 in `tier1-v3/`). Remaining names still use drawn versions.

## Core design (my spec — do not change without asking)

- **No classes. Three heroes** (30 Dec 2026): Hero 1 teal (Super Mushroom/Grow!), Hero 2 violet (Vibranium Shield/Cap's Ricochet), Hero 3 cobalt (Master Sword/Skyward Strike), each with its own weapon, HP, skill slots, sets and fusions. `G.heroes[3]`; `G.player` is only a lead-hero alias for legacy code, `G.active` is the hero whose turn it is. A hero who falls stays down for that wave; the run ends only when all three fall. Between waves everyone revives, heals fully, and resets to formation (x 140/280/420, y H-90) with buffs, counters, cooldowns and stuck visuals cleared — orbs must never start a wave where they ended the last one.
- **Loot:** at the end of each wave you get **2 picks** (30 Dec 2026), each buying 1 of 3 loot cards or skipping to save War Points (WP): a **weapon** or a **stackable skill** (at least one of each guaranteed; third random; reroll 10 WP, then +5). **The shop reads top to bottom:** 1 tap a card, 2 tap the hero who gets it, then buy (`showLoot`, `heroRow`). All three heroes are always listed with weapon and skill slots, and each row says what the open card would do for that hero (New skill, Skill up 1 to 3, Full: swap a skill, Already fused it). The best fit is preselected (`bestHero`). Each card is rolled with one random hero in mind, not the selected one. The Fusions screen covers the whole team; hero buttons appear when several heroes have parts. Card price by rarity is `BAL.price` (pA 30, pB 16). There is no separate weapon upgrade.
  - A weapon replaces your current weapon (the old one sells for 30% of its price). Buying the same weapon again raises it a tier, priced as the improved weapon. It, **extends your hitbox/reach**, and **carries its own unique skill**.
  - A skill stacks levels onto your build. Higher-rarity skill loot grants +2/+3 levels.
- **Rarity:** Common → Uncommon → Rare → Epic → Legendary → Galactic → Dimensional → Celestial → Mythic → Eternal. Higher tiers unlock as waves climb (the bar was removed from the screen to save space) (max tier ≈ wave/2+1), but individual rolls can still come back Common. There is pity: at least one loot card is near your Best Drop tier.
- **Skill categories** (every skill, including weapon skills, has exactly one):
  - `[Collide]` — triggered on collision with an opponent (usually after N collides)
  - `[Bounce]` — triggered on contact with a wall (usually after N bounces)
  - `[Active]` — triggered when an event occurs (death, kill, low HP, high velocity, enemy low HP, etc.) or on a timer (`every`)
  - `[Passive]` — always in effect, or fires on its own when its moment comes (revives, low-health and reaction skills are Passive, not Active; Active is tap-to-arm/timer skills)
  - `[Tag]` — charges when an ally crashes into you on your side's turn (added 30 Dec 2026: Baton Pass, Fusion Dance, Senzu Bean, Helping Hand, Dynamic Entry). Bounce/Collide/Tag only charge on the acting orb's own turn — being knocked into a wall/enemy, or your blade being rolled into, does not charge them.
  - Skills may have cooldowns and/or counters. Counters and cooldowns are shown live on the build panel.
- **Skill effects are drawn from anime, games and movies.** Examples I specified: Gear V (One Piece), Force Choke (Star Wars), Second Wind (Sekiro).
- **Enemies spawn with skills of their own**, progressively harder: none on wave 1, then more skills at higher levels; tanks/dashers appear waves 3–4; an elite every 5 waves with 3+ skills and a better weapon. Enemy weapon unique skills only switch on from wave 3 (or for elites). Enemies are listed under the arena (tap one to pause and read its skills) and each has a card with its health bar and skill icons. Only the skill that is firing shows above its orb. Later waves get stronger opponents, not more of them beyond the Bounce Mode counts below.
- **Skills and items change how the sphere looks.** This is solved with a visual priority stack so overlapping effects stay readable:
  1. Transformation aura (only strongest shows): Gear V white rubber cloud/squash > Kaio-ken red flame > Senbonzakura pink > Phoenix blue > Ultra Instinct silver
  2. Passive marks (max ~two): Sharingan red eye spinning on the sphere, Infinity rings orbiting, Haki red lightning
  3. Weapon sprite orbiting as the actual hitbox, plus particles/banners on triggers
  - Keep this layering when adding visuals. Never stack every effect at full opacity.

## Bounce Mode only (29 Dec 2026)

**Bounce Mode is the only mode.** Josh removed Auto Mode on 29 Dec 2026: no mode picker on the start screen, `MODE` is a constant `'bounce'`, stored/query mode values are ignored, and `BM()` remains only as a constant-true helper for the shared skill code. Do not re-add a mode choice. All Bounce Mode rules are in the `bounce mode: turns` block of the script.

- **Your turn:** drag back anywhere in the arena, aim, let go. Orbs slow down by friction and stop. The aim is a Monster Strike style arrow (`drawArrow`): thin tail behind the orb, big head in front, longer and redder with power, and a faint beam on to the first thing the shot meets. Enemies use the same arrow in purple. Power follows the drag length.
- **One turn order for everyone.** Each orb has `at`, the time until it acts; the lowest acts next (`nextUnit`, `advance`). Acting costs `delayOf(e)`: 160 per hero, 110 dashers/bosses, 210 normal enemies, 300 tanks and normal enemies when more than 5 are alive. Heroes start staggered (at 0/70/140) interleaved with enemies (35, 100, 165…) so turns alternate hero/enemy. Ultra Instinct lowers delay. Stuns call `loseTurn` (+100, or +60 for heroes and bosses; second push counts half, third nothing). `haste` (-60) is used by Kaio-ken, Flying Raijin, King Crimson and Baton Pass.
- **Turns count overall** (30 Dec 2026, Joshua): one turn is any unit's turn, heroes and enemies alike (`G.turns`, incremented in `unitStart`). Every timer ticks at the start of each overall turn — cooldowns, buffs, burn, clones, floor objects, domains and arena-wide effects (slow/frozen/ice/rubber). One overall turn is worth `TURN_S/2` (2) seconds of duration, and cooldowns are written x3 in overall turns (`cdTurns`, `cdTxt`) so pacing is roughly preserved; cooldown reductions are likewise x3 (Tanjiro/Helping Hand/Time-Turner/Void perk/Ultra Instinct dodge). Overtime rage starts at overall turn 100. Bullet Time lasts at most 3 overall turns (The One's slow 2). Sonic's Gotta Go Fast triggers every 5 overall turns (`at -= 50`), not per wave. Clones act only on their master's turn (`clone.master`).
- **Turn order strip** (`turnOrder`, `renderOrder`): next 8 turns, NOW first, chips slide and say UP or DOWN. Enemy chips carry their letter badge; hero chips carry their number in their hero colour (teal/violet/cobalt, matching the badge on the orb and the hero row below). A red enemy badge acts before your next hero. Tap a chip to read that orb. The hero whose turn it is also gets a coloured ring in the arena, a highlighted row, and 'HERO n to shoot' in the green bar.
- **Enemy turn:** the enemy pulls back, sweeps its aim and grows its arrow before it shoots (`planShot`, phase `foeAim`).
- **Weapons spin all the time, also at rest and while you aim.** Any blade hurts whoever rolls into it, so when you let go matters. Hits only count while an orb is rolling, and only between the rolling orb and an opponent. Crash damage comes only from the orb whose turn it is.
- **Turns instead of seconds:** durations are written once, in seconds, and count down at `TURN_S/2` per overall turn (see above). Text that differs is in `BTXT`; duration text is in overall turns.
- **Tap skills** (`isTap`): everything on a timer, plus Kaio-ken, Lunge, Grow! and Atomic Breath. Tap one to arm it for the next shot, one per shot. Hold any skill to read it.
- **Position:** posts, walls and blocks stop shots and blades (beams pass). Hitting several enemies with one shot adds 15% each (CHAIN). Beams pick the line with the most enemies. A launched enemy that hits another enemy slams both.
- **More enemies:** 4 at wave 1, up to 7 (three heroes need more targets). Numbers are the `b...` entries in `BAL`, plus `v0`, `fric` and `chain`.
- Collision damage in Bounce Mode grows with the wave (`bBodyW`), because crashes are the main attack.
- There is no mode parameter any more; `?mode=auto` is ignored.

## Damage model (explicit — keep it clean)

Two distinct damage types, and the distinction is the build axis:

- **Collision damage = fixed base × impact speed.** Player base 13, clones 9, normal enemies 7, tanks/elites 10. Speed factor = relative impact speed / 260, clamped ×0.35–×1.8. Grey damage numbers. Never crits. Grow multiplies the base.
- **Weapon damage = fixed weapon damage × crit.** Speed does not affect weapon hits. Base crit 10% at ×2; Sharingan adds crit chance and multiplier. No hidden damage multipliers from other skills (Haki = knockback, plus separate skill damage when the enemy slams into something, Senbonzakura = reach/spin, its petals are separate skill damage, Kaio-ken = velocity only — velocity feeds collision damage).
- Skill/DoT damage is separate and scales with skill level and wave.

Velocity builds make collisions hurt; crit builds make the weapon hurt. Preserve that.

## The 52 loot skills

The text, trigger, counter and cooldown of every skill live in `SKILLS`. The card shows the trigger (`need`, `every` or `on`) and then `desc`, so never repeat the trigger in `desc`.

Prefer skills that change the arena or put something on the floor over plain damage. Existing examples: Gear V (rubber walls, posts and blocks), Let It Go (ice floor), Domain Expansion (a wall enemies cannot leave), Portal Bounce (linked portals), Block Drop (blocks to bounce off, three clear), TNT, Gravity Well (black hole), Spider-Sense (web), Kaio-ken (fire trail), Time Stop, Shai-Hulud (a sandworm swallows an enemy), Twister, Power Pellet, Bullet Time.

**No generic names.** Josh wants the exact move, not the category: Senbonzakura rather than Bankai. Renamed on 29 Dec 2026 with ids unchanged: bankai = Senbonzakura, domain = Malevolent Shrine, timestop = The World, gravity = Chibaku Tensei, phoenix = Blue Phoenix, standrush = Ora Ora Rush, portal = Portal Gun, tetris = Tetris Drop, twister = Dorothy's Twister, calllightning = God of Thunder, holylight = Avalon, ricochet = Cap's Ricochet, lunge = Elite Lunge.

Third batch (code in the `second skill batch` block: `triggerMore`, `stepPropMore`, `stepMore`, `drawPropMore`): Ashisogi Jizō, Kyōka Suigetsu, Getsuga Tenshō, Flying Raijin, Amaterasu, Shinra Tensei, Zoltraak, Explosion!, The Rumbling, Dracarys, King Crimson, Chain Chomp, Sentry Gun, Fullmetal Alchemy, Death Note, Serious Punch, Gate of Babylon, Estus Flask, You Shall Not Pass, Bungee Gum. Fusions: Infinite Tsukuyomi, Mugetsu, The Black Dread. Extra fx strip names: goldenbaby, dragon (loops), explosioncast (once).

Pop culture batch: The One Ring, Shai-Hulud (Dune), Power Pellet (Pac-Man), Blue Shell (Mario Kart), Bullet Time (The Matrix), Twister, Atomic Breath (Godzilla), Horcrux (Harry Potter).

- **Combos** (`COMBOS`): which skills feed which, with the sentence the loot screen shows. Add a line for every new skill, and only claim what the code does.
- **On-death engine** (`onFall`): a revive or a fallen clone sets off Zenkai Boost, Susanoo, and on a revive Phoenix Heart, Grow! and Holy Light.
- **Slams** (`launch`): a launched enemy takes damage at the next wall, post or block, 60% more on rubber or blocks.
- **Archive** (replaced the Skills and weapons codex, 30 Dec 2026): only skills/weapons the player has **chosen before** are revealed (`markSeen` on loot pick, fusion and the starting Super Mushroom/Grow!; stored `orb.seen`); everything else is a ??? card. Enemy skills do not count. Daily run button removed the same day.
- **Tutorial:** basic skippable 3-step banner on the first run only (`tutStep`, stored `orb.tut`): Hero 1 drag/aim/let go, then tap GROW! to arm it — step 2 only shows on a turn where the active hero actually has Grow! ready — then shoot with it armed. Skip always visible; Replay tutorial in the pause menu.
- **Tap to inspect:** tapping any arena element or obstacle (`inspectAt`) opens a popup naming it, who spawned it (you / clone / enemy letter / arena) and the skill box of the skill that made it; stone blocks and posts say no skill made them. A tap is a short press with <12px movement, so it never fires a shot.
- **Floor objects** (`G.props`, `stepProps`, `drawProp`): block, tnt, portal, hole, web, fire, stand, pellet, worm, wormup, storm, breath. Anything an enemy puts down has a dashed red ring.

## The 18 themed weapons (each with a unique skill)

Lightsaber → Force Choke; Zanpakutō → Bankai; Super Mushroom → Grow! (grow huge, heavier collisions, heal; starting weapon); Mjolnir → Call Lightning; Excalibur → Holy Light; Keyblade → Trinity Limit; Master Sword → Skyward Strike; Buster Sword → Omnislash; Elder Wand → Avada Kedavra (opponent below 50% HP); Infinity Gauntlet → The Snap (all opponents lose % max HP); Nichirin Blade → Flame Breathing (ignite on collide); Samehada → Chakra Drain (lifesteal); Tessaiga → Wind Scar; Frostmourne → Soul Harvest (+weapon damage per kill this wave, heal, raises a ghoul); Energy Sword → Lunge; Vibranium Shield → Shield Ricochet (every bounce); Power Ring → Hard-Light Construct (periodic fist); Poké Ball → Capture! (a normal enemy below 25% HP fights for you for 10s).

Weapon stats: damage = 12 × 1.5^rarity × per-weapon multiplier × wave scaling; reach and spin are per-weapon (e.g. Buster Sword long/slow, Energy Sword short/fast); weapon skill level = 1 + rarity/3.

## Systems added 29 Dec 2026

- **Weapon stances** (`STANCE`, `stepWeapon`): held (spins), aimed (tracks and fires: Elder Wand), hover (floats, darts out: Super Mushroom, Power Ring, Infinity Gauntlet), thrown (leaves and returns: Vibranium Shield, Poké Ball). Buster Sword swings in heavy arcs, Energy Sword stabs, Mjolnir is thrown when its lightning triggers.
- **Weapon growth** (`GROW`): each hit improves one stat for the rest of the wave, 10 stacks max. Shown on the card.
- **Skill slots per hero** (30 Dec 2026): 1 open slot to start, +1 every 5 waves (2 from wave 6, 3 from wave 11), capped at 3 (`slotsAt`, BAL.slots0/slotEvery/slots = 1/5/3). The weapon's own skill does not use a slot. Enemies share the cap; elites/bosses keep 3 skills. When a hero's slots are full a new skill replaces one of that hero's skills, and more cards offer skills that hero owns or can fuse. Fusions are per hero: both parts must be on the same hero.
- **Fusions** (`FUSIONS`, 17): two specific skills at level 2 merge into one and free a slot. The two parts are never offered again (`spentBy()`, per hero).
- **Fight choice:** normal or hard, enemies and arena shown first. Hard gives better loot and War Points. **Bosses** (`BOSSES`) every 5 waves, each with one timed attack shown by a bar.
- **Arenas** (`ARENAS`): dojo, garden posts, ice bumpers, pit, volcano spikes, plus designed Pinball Parlour / Boost Circuit / Rail Yard with boost pads and pinball rails (31 Dec 2026, see below).
- **War Points** come from kills and wave clears, and pay for loot cards and rerolls. Fusing is free. A card can be locked.
- **Results screen, daily run** (seeded, same for everyone, no online leaderboard), sound effects.
- Weapon hits count as half a collide. Stunned orbs' weapons stop too. An enemy Capture deals a heavy hit instead of killing. Speed skills now raise collision damage.

## Current balance

- All main numbers are in the `BAL` object at the top of the script.
- Heroes: 150 HP each, +33 max HP each and a full heal between waves. **Two loot picks per wave** allocated per hero (30 Dec 2026). Rebalance for three heroes (reasoned, then bot-checked): 4 enemies wave 1 scaling to 7 (boss waves one fewer), enemy HP ×1.35 in Bounce Mode with crowd growth capped, enemy weapon damage ×0.55, enemy crash base ×1.25, hero weapon hits ×0.7, hero turn delay 160 vs normal enemy 210 / tank 300 / dasher+boss 110, elite HP ×1.25. Enemy HP slope 19, late growth 1.05 and enemy weapon damage x0.96 per wave from wave 6 to 12, then the late scaling below.
- Enemies: HP = (34 + 22×wave) × type (tank 1.8, dasher 0.6, boss 1.4), growing 15% more per wave after wave 6. Their skill and burn damage to you is halved. Weapon damage ×0.48 (boss ×0.6). The old extra opponents became strength: `crowd` in `genFight`, tuned with `BAL.foeHp` and `BAL.foeDmg`.
- After 60s a fight enters overtime and all damage rises, so no fight stalls.
- Simulated 30 Dec 2026 with the dumb test bot (`?auto&bot=1200&seed=X`, aims at nearest enemy, buys sensibly, never rerolls): 8 seeds died on waves 5–15, median about wave 9, no console errors. A human aiming, allocating and rerolling should go further; treat wave 5 boss as the first wall and retune from real runs, not from the bot alone.
- Skill card rarity: +1 level (Common, Uncommon), +2 (Rare to Galactic), +3 (Dimensional and up), plus 6 max HP per rarity step. Second Wind takes levels like any other skill, but gives 1 revive a wave, 2 from level 5 and 3 from level 10 (Josh, 31 Dec 2026; `reviveCount`).
- DoT must be frame-rate independent: fractional damage accumulates (`dotCarry`) and only whole points land. Scheduled multi-hits run through the game tick (`G.scheduled`), never `setTimeout`.

## Code architecture (single script in index.html)

- `SKILLS`, `THEMED` and `FUSIONS` all register into the `SKILL` lookup. `iconFor(id)` resolves icons.
- Entities are generic: player, clones and enemies share `newEntity`. `skillLv(e,id)` = levels + weapon skill level + set bonus. `opponents(e)` flips by team, so every skill works for enemies.
- Triggers: `charge()` bumps counters, `triggerSkill` holds counter-skill effects, `activeSkills` holds event triggers, `damage(src,tgt,amount,kind,label)` enforces the damage model (`weapon|body|dot|hit`), and `label` feeds the results screen.
- `tick(1/60)` is a fixed step at every speed. Anything that affects a fight must use `R()`, `rnd`, `irnd` or `choice` (seeded); `fx()` and `Math.random` are for visuals only, or daily runs stop matching.
- The arena is 560×668 logical, drawn on a canvas of about 336×401 whose exact size `fitArena` picks, so every art pixel is a whole number of screen pixels. That pixel layer is `ctx` (offscreen). The visible canvas is `hi`, `HK` times larger: call `onHi()` to stamp the pixel layer and draw something sharp on `hi`, and `flush()` stamps what is left. Only hero pictures (`litPic`) and skill signs (`iconCard`, `drawSigns`) use `hi`. Josh, 31 Dec 2026: keep everything else in the old pixel look (a courtyard arena, new arrow, health bars and 3D characters were mocked up and dropped). Draw with `line`, `circ`, `disc`, `text` and `blit`, never smooth arcs or gradients.
- Test hooks: `?auto`, `?wave=N`, `?loot`, `?next` (fight choice), `?sim=SECONDS`, `?demo`, `?fusions`, `?archive`, and `?bot=SECONDS&seed=S&stop=loot|loot2|hero2|hero3|waveN` (dumb auto-player; result JSON in `window.__bot` and the document title, errors in `window.__errs`). `window.__game()` returns state.
- **Continue:** `saveRun` runs at each wave's start and on every shop, relic and fight-choice screen (`at`). `restoreRun` puts you back on that same screen with the same cards, lock, picks left and WP, or in the same fight, hard included. A lost run is cleared, so Continue only resumes a run that is still alive. A new run field that must survive a refresh goes in both.
- Screens: the fight and the loot screen each fit one phone screen with no scrolling, checked at 360x600, 390x664 and 430x932. Loot cards say New weapon or Weapon up (blue) and New skill, Skill up or Swap skill (brown). Everything is tappable, and the build row is patched in place (never rebuilt each frame) so taps are not lost.
- **Who fired what:** see Skill feed under UI rules. A trigger also rings the fighter, flashes its slot or enemy card, and sounds different for each side.
- **Boxes:** every explanation is split into labelled boxes (`box`, `skillBox`): what changes, the skill (header in its tag colour with trigger and cooldown, shown as "12s CD"), combos, set bonus, fusion. Do not go back to loose paragraphs.
- Look: heroes, enemies, icons and the arena are pixel art. Menus and fight panels are smooth, see "Menu look". No emoji. Keep the COLLIDE, BOUNCE, ACTIVE and PASSIVE tags on every skill.

- **Graphics rationalisation (31 Dec 2026, Joshua approved sheet):** one hero-anchored style — chunky silhouette, bold dark outline, saturated flat fills, 2-step shading, no gradients/glow. Early skill icons 0-20, Tag 52-56 and all 17 fusion icons redrawn true-pixel 36x36 transparent cutouts (<=15 colours, unified #2a231c slot tile in CSS, pixelated rendering for <=44px icons; turn-order portraits stay smooth). Weapon loot icons (44x44) and arena sprites redrawn from same master art (shared silhouette/colour, ink outline, gradient discs gone). Tier-2 fx strips added (rasengan, purple, blueshell, twister, gravity, portalblue, portalorange, explosioncast, letitgo; 6 frames, whole effect in frame); firestorm/fire/pellet/web/tnt remain canvas-drawn. Fx strips render with high-quality smoothing matching heroes; zig/claw beams got ink underlay + white core. Heroes/enemies/tier-1 fx v4/relics/UI unchanged. New art must match this spec and be shown on a contact sheet before push.

- **Designed arenas + scaling (31 Dec 2026, Joshua approved sheet):** new rotationally-symmetric arenas Pinball Parlour, Boost Circuit, Rail Yard (wave 3+ rotation) and Garden retrofit with launch pads; dojo/pit/volcano/ice/boss unchanged. No random element gen, no gateways (Joshua abandoned). Boost pads: x1.6 velocity within ~60° of chevrons at speed >120, 1.4s/unit cooldown, against = nothing. Pinball rails: capture on crossing the track entry (see below; originally gold mouth within ~57° at speed >170), guided Catmull-Rom wire path, gravity-fed 560→800, elevated draw + shadow, no hits either way while railed, exit launch max(rail speed,640), 1.2s re-entry cooldown. Aim trace and enemy AI account for pads/rails; tap-to-inspect explains both; MP deterministic from arenaId, rail state {r,s,v} in snapshot.
- **Weapon growth tamped (31 Dec 2026):** repeat-buy multiplier diminishes 1+0.5*0.7^ups (converges ~x4.3 total, was x1.5 every buy forever), price +75% per previous upgrade. Secondary caps: soft velocity cap (past 950 counts 35%, hard 1250), Luffy Rubber Body diminishing capped +60%, speed bonuses additive capped x1.6, crit cap x3.25, relic/chain/Soul Harvest caps. Card damage 1.5^rarity unchanged by design.
- **Fusion shop cards (31 Dec 2026):** fusions are purchasable shop cards priced by rarity (FUSE NOW consumes both parts at level 2+, FUSION UP levels owned, NEEDS BOTH PARTS otherwise), entering skill pool at 50% weight when eligible/owned. WP-to-upgrade-fusion flow deleted; Fusions screen recipes-only.
- **Skill levelling + Active rule (31 Dec 2026):** skill efficacy already scaled with level; UI now states it ("stronger effect, +N max health"). Active = tap-to-arm only; Avada Kedavra, Soul Harvest, Capture! relabelled Passive (Arc Reactor no longer boosts them).
- Portrait fight size: on phones the arena is limited by height (Chrome's top bar leaves about 412x743), so every rem in the hero rows shrinks it. The hero portrait is absolutely placed so it never sets the row height. Check the arena at 412x743 after any fight panel change: at least 313 px wide.
- Turn order seats are cached by wave, fighter, turn AND who the fighter is, because Continue swaps the heroes after the first draw.

## Bug and balance pass (31 Dec 2026, Singapore time)

Josh asked for this overnight ("do the relevant fixes autonomously"). Numbers, method and before/after tables were measured with a computer player, not people.

- **Late scaling:** enemies used to get weaker for ever after wave 6, so a run that passed wave 12 never ended. From wave `BAL.lateFrom` (12) enemy health grows x`lateHp` a wave and everything they hit with grows x`lateHit` (`BAL.hitLate`, applied in `damage()` and `genFight`). Bosses also gain `bossGrow` health a wave over their crowd after wave 5.
- **Extra picks: REMOVED (31 Dec 2026, Joshua)** — no buying picks with WP. `buyPick`/`extraCost`/`xpick` deleted; spare WP goes on rerolls and cards.
- **Tag rule:** every Tag skill launches the tagged hero (`tagLaunch`), and a launched hero counts as acting (`e.tagGo`): crashes and blade hits deal damage and charge its skills until it stops. The shooter keeps most of its speed on a tag. Speeds: Dynamic Entry 1000, Baton Pass 950, Fusion Dance 750, Senzu Bean and Helping Hand 650 (a full shot is 1320).
- **Fusion cards:** a fusion that is ready or owned is now offered (`mkItem` used to roll one and overwrite it).
- **Skill and relic numbers:** outliers were pulled in both directions; the live numbers are in `SKILLS`, `FUSIONS` and `RELICS`. Zenkai Boost also fires once a wave when its owner drops below half health. Heart Container adds 12 health a wave.
- **Fixed:** page freeze when an aim line met two linked rails (`trace` uses each rail once); enemy clones, ghouls and captured orbs now expire; burn no longer eats barriers; counters of Second Wind, Undying, Horcrux and Zenkai show their real state.

## Legends: heroes sold in the shop (31 Dec 2026)

Josh: gate some heroes behind waves, make them stronger with better skills, and let the player select and buy them in the shop.

- **Nine existing heroes are legends** (`LEGEND`, char: wave to beat): Killua, Guts 5; Kratos, Raiden Shogun 10; Gojo, Frieren 15; Goku, Netero 20; Saitama 25. They are never offered at the start of a run (`STARTERS` is the other 23, solo and rooms). The gate is per run: beat the wave and they start appearing as **hero cards in the normal shop pool** (31 Dec 2026, Joshua — no separate Heroes menu; `showLegends` deleted).
- **Buying** (hero card, `swapHero`): costs WP and **uses the pick**, like any other card. The first shop after an unlock wave always offers one (`makeLoot` fresh check); after that hero cards roll in the third slot (~30% when no relic) like relics. No duplicates of team heroes (`blocked`). In a room it is the normal `buy` intent. Price `legPrice` = 100 + 2 x wave x (5 + wave): 200, 400, 700, 1100, 1600. The legend takes the place of a hero the player chooses and keeps that hero's weapon, skills, levels and forks. 
- **Stats:** 25% more health (`BAL.legHp`, also on the health gained per wave), 15% more weapon and crash damage (`BAL.legHit`).
- **Passives** (these replace the older descriptions elsewhere in this file): Killua keeps all his speed when piercing and chains lightning; Guts up to +80% and survives the first killing blow each wave (`gutsUp`); Kratos +40% crashes and 8% heal below half health; Raiden's kills ready all skills and move her up (`musou`, once per turn); Gojo also has 3 turns shorter cooldowns and a wave barrier; Frieren +30% skill damage, +60% on bosses; Goku up to +100% crashes and Super Saiyan once a wave below half (`ssj`: heal 30%, moves up, +30% damage, gold aura); Netero's palm every 2nd bounce hits an area; Saitama +150% every 3rd shot. Their Tag skills are stronger too (`CHAR_TAG`, `fireCharTag`). Renamed so no name is used twice: Saitama's passive is Consecutive Normal Punches, Frieren's is Mana Suppression.
- Gates, prices and strength are Claude's choices, not confirmed by Josh.

## Working rules

- Vet every change after making it before showing me: render at mobile size (~430px) and desktop, screenshot-check loot/build/arena, and run a simulated wave (`?auto&sim=15`) to confirm fights resolve and loot appears. Say plainly what was not runtime-tested. Duplicated markers/buttons look unprofessional.
- Keep blurbs short and space-efficient; no duplicated information.
- Suggest/mock up first when I ask for ideas; implement when I say implement. Always push finished, tested changes to main without asking first, and state exactly what changed. The game file is large because art is embedded — push it as one file.
- Balance calls are mine: present numbers and options, do not silently retune beyond a fix I asked for.
- New skills/weapons should follow the same pattern: one category, counter or event trigger, cooldown, stack scaling, a visual layer that fits the priority stack, and they must work when an enemy rolls them.

## Deepening update (31 Dec 2026, Joshua's picks from Claude's report)

Built on Claude's 3d31bf4. Decisions: no half-level swaps; win at wave 30; forks are a choice of two improvements, not new skills.

- **Character Tag skills** (`CHAR_TAG`, `fireCharTag`): every hero has a Tag skill as well as their passive, unlocking at wave 5 (portrait badge just reads TAG (greyed until wave 5); selector/archive show the tag skill name with '(unlocks at wave 5)' at the end of its text, never 'TAG W5'/'Tag (wave 5)' (Joshua, 31 Dec 2026); tap portrait to read). Fires when an ally bumps them, once per shot, own cooldown in overall turns (6–14). Goku Spirit Bomb, Naruto Shadow Clone Jutsu (clone), Luffy Gum-Gum Slingshot (launch, crash x1.4), Gojo Limitless Repulsion (barrier + push), Tanjiro Hinokami Kagura (fire ring), Mario Fireball, Link Remote Bomb, Pikachu Thunderbolt (shock 2 + stun), Sonic Ring Dash (both haste), Kirby Snack Time (both heal 8%), Master Chief Armor Lock (both barrier), Kratos Leviathan Axe (axe + weak), Ichigo Moonfang Crescent, Josuke Restoration Punch (tagger CDs -6, burns fixed), Denji Chainsaw Launch (launch + heal), Geralt Aard Shockwave (knockback wave). Loot Tag skills unchanged.
- **Shop base levels scale with wave** (`waveBase`): skill cards grant rarity levels +1 per 4 waves (cap +7); weapon skill level also rises. Tiles show +N levels. No half-level swaps (rejected).
- **16 new heroes (31 Dec 2026, Joshua approved sheet):** roster 16 → 32. Sheet chopped with overlap windows, strict magenta key, despill, 224x224, palette-quantized 256 colours (~362 KB base64 total; file ~4.29 MB). Sprite rule: character FITS inside an invisible circle, head 2/3, body bottom 1/3 — not literally drawn as a circle/egg backdrop; SpongeBob stays square. Killua was smaller in his cell and scaled up to match. Albedo's small crown kept as approved. Passives (indices 16-31): Netero 100-Type Guanyin (palm every 3rd bounce), Hisoka Bungee Gum (crash gum + bounce yank, shares loot-skill gum/yank code at lv1), Albedo Guardian (wave barrier, +25% crash while it holds), Raiden Shogun Musou no Hitotachi (kill = cooldowns -6), Killua Godspeed (pierces enemies: `pierce` in `bumpB`, keeps 92% speed per enemy), Saitama Serious Punch (every 5th shot crashes +120%; no-slot variant not implemented — engine keeps his slots), Aang Airbending (bounce gust shoves nearby enemies), Shrek Ogre Roar (crash stun 0.45s/4s), SpongeBob Absorb (-20% damage taken), Guts Berserker (up to +50% crash/weapon as HP falls), Gandalf You Shall Not Pass (wave barrier, crashers hurled back), Lara Croft Dual Pistols (weapon hit shoots nearest, 1.2s CD), Frieren Zoltraak (+25% skill damage vs bosses/elites), Edward Elric Alchemy (crash spikes, 3s CD), Totoro Launch Pad (allies bumping him launch full speed, crash x1.2), Power Blood Hammer (12% lifesteal on weapon/crash). Tag skills (wave 5, same CHAR_TAG system): Hundred Palms, Bungee Card, Guardian's Devotion, Electro Slash, Lightning Launch, Serious Punch (huge), Air Scooter, Swamp Roar, Bubble Barrier, Dragonslayer Cleave, Staff Slam, Akimbo Fire, Zoltraak Beam, Transmutation Spikes, Totoro Bounce, Blood Scythe. Archive gained a Heroes tab listing all 32 with passive + Tag. Hero select/archive/turn order/loot tabs/multiplayer all read CHARS/ICONS.chars by index, so the roster flows through; multiplayer guests need the updated build to see new sprites.
- **Damage smoothing** (`BAL.dmgWpn/dmgBody .85, dmgSkill 1.1`, heroes only, in `damage()`): weapon/crash down, skill damage up. Bot-measured skill share of damage ~42% → ~58% (shop levels, forks and character tags stack on top); runs go deeper.
- **Win at wave 30, then Endless** (`BAL.winWave`, `G.won`): beating wave 30 wins the run; play continues, header reads ENDLESS. **Past runs** menu on start + results screens (`orb.runs`, last 20: date, heroes, wave, won/endless, kills, bosses, WP). Solo only.
- **Skill forks** (`forkOpts`, `queueFork`, `showFork`, `h.forks`): at level 5 choose Power (+35% damage from that skill) or Tempo (needs 1 fewer / cooldown 3 turns shorter) / Vitality (+50 max health, passives). Covers all 57 loot skills + 17 fusions; weapon skills excluded. Skills that deal no damage themselves (`NO_DMG`) offer Vitality or Might (+10% crash and weapon damage) in place of Power, so no option is empty; for loot Tag skills Power makes the launch crash 35% harder. Choice screen interrupts the shop after the pick (`showLoot` and `showNext` both show it first, so a refresh keeps it). In a room the player of that hero chooses (`mpChooser`), via the `fork` intent; the letter travels as `k2` because `mpAsk` uses `k` for the step. Fork cleared if the skill is swapped out or fused away. Existing level 5/10 perks unchanged.
- **Boss weak points** (`e.wpA`): glowing spot on the boss jumps sides every overall turn; hits landing from that side deal double (weapon, crash and skill hits). Tap it or the boss to read.
- **Weapon parry**: a hero's weapon segment destroys enemy projectiles it touches (PARRY float, 2s per-hero cooldown; thrown enemy weapons return to their owner). Hero projectiles are not parried.
- **Heaven/Hell zones DELETED (31 Dec 2026, Joshua: 'heaven and hell look janky as hell - delete'):** Afterlife arena removed from rotation entirely (zone rendering, end-of-turn heal/burn, inspect text gone). Do not re-add. Saved runs naming 'afterlife' fall back to Dojo on restore.
- **Cellblock arena** (wave 6+): central jail, top/bottom gates open 3 overall turns then locked 3 (`jailLocked` derived from `G.turns`, countdown drawn, announced on switch). Bars stop shots and blades via `coverHit` and orbs in `stepEntity`; a new obstacle needs both. Whoever is inside when it locks stays inside; an orb caught in a gate is put back on its own side.
- **Infinity Gauntlet nerfed**: Snap 22%+5%/level max health → 10%+2.5%/level (cap level 6, elites still x0.4), cooldown 26s → 30s.
- Per-wave hero timers in `G.turns` (such as `ctReady`) must be reset in `spawnWave`, because turns restart at 0. MP: new state is plain data on G/entities (forks, forkQ, won, wpA) so snapshots carry it; jail state derives from turns. Rooms with forks tested with two browsers on the emulator; not on real phones.
- **Pinball rail look:** chrome wire ramp version REJECTED by Joshua (31 Dec 2026) — see 'Shop, rails, Dracarys' below for the restored old look.

## Relic row: 51 relics that work in order (31 Dec 2026)

Josh asked for a relic menu where the order can be swapped, and 30 new relics with Balatro and Batomon style synergies.

- **Order is the rule** (`relicMul`, `relicPower`, `RM`): relics work left to right. A `+` relic adds to the running total, an `x` relic multiplies what is there so far, so `+` before `x` is stronger. The 21 older relics keep their numbers and count as `x`. Past x3 the total counts half, and x5 is the ceiling (`relicCap`). Everything that grows has its own cap too: no relic may grow without limit.
- **This shot** (`G.sh`, reset in `unitStart`): b wall bounces, c crashes, n tags, t heroes tagged, s skills fired. Hooks are wrappers next to `relicHit`, so the fight code stays as it was.
- **Run counters** (`G.rg`, saved with the run): candy, stuff, suit, star, pack. Give a new growing relic a key here and a cap in `RM`.
- **Copies** (`relicAt`, `relicRow`, `rn`): Mirror Shield copies the relic on its right, Ditto the first one. `NOCOPY` lists relics that change a rule once. Count a relic with `rn(id)`, not `has(id)`, when a copy should double it.
- **Attack relics** (`relicHit`) hit through `G.scheduled`; Double Cherry and Wildfire Jar only affect attacks on their left.
- **Offers:** relics that need company (`NEEDS`) only appear once you hold it. `RW` lists which relics work together, for the "Works with your" line.
- **Menu** (`relicInfo`): opens from the fight panel and the shop. Drag, or First, Left, Right, Last. The label under each relic is its best value in this order. Only `orderRelics` changes the order: between shots, in the shop or on the fight choice. In a room any player on the heroes' side may do it (`order` intent).
- The gold number beside Relics in the fight panel is what the row is worth on this shot, before bonuses that depend on the target or kind of hit.
- Icons: 12x12 pixel maps at 3x, same style and background as the first 21.

## Magenta fringe fix (31 Dec 2026)
Joshua reported magenta borders on sprites. Root cause: sprites chopped from magenta sheets were resized (Lanczos) with magenta RGB in transparent pixels, blending a 1px magenta/purple outline into every edge; the old strict fringe check (r>180,b>180,g<90) missed it because the blended outline is dark purple-black, not bright magenta. Affected all 32 heroes and 16 enemies (magenta-tinted edge pixels: heroes 16,528, enemies 16,083 by r,b>g+28 within 2px of transparency). Fix: unblend magenta from semi-transparent edge pixels, despill dark magenta-tinted outline band (cap r/b near g, luminance<165 so legit pink/purple art like Kirby, Raiden, mushroom survives), kill low-alpha pink halo. Fx strips got unblend+halo only (their purple is mostly legit). Skill/fusion/weapon icons are binary-alpha true pixel and were already clean; relic icons are coded. After: heroes 98, enemies 189 magenta edge pixels (residual legit pink/purple edges). Sprites re-quantized 256 colours; file 4.34MB -> 1.93MB. Lesson: when chopping from magenta, set transparent RGB to nearest foreground colour (or premultiply) BEFORE resizing, and fringe-check with a loose magenta-hue metric on dark background, not strict bright-magenta.

## Blue Phoenix aura + summon sprites (31 Dec 2026)
- **Blue Phoenix is an aura, no bird graphic** (Joshua): the phoenix fx strip is removed from ICONS.fx and never drawn. While `e.phoenix>0`, drawSphere draws coded blue flame tongues + feather motes rising round the orb behind the sprite, in the Haki/Ultra Instinct aura style. Do not re-add a bird sprite superimposed on the hero.
- **Summons render as smaller tinted summoners** (Joshua): `ally()` records the summoner's `char`/`sprite` and a `tint` on the clone; drawSphere draws that sprite at 84% size through a cached tinted copy (`tinted()`), pale blue-white for Shadow Clones/Naruto tag/clone-rasengan shots, gold for Capture! summons. HP text and badges unchanged. Generic purple clone orb only as fallback when no sprite is known.

## Interior magenta pockets (31 Dec 2026)
Joshua: Lara still had magenta after the fringe fix. Cause: enclosed background pockets between hair/arm/torso were painted purple-grey in the source sheet (not bright magenta), so keying + edge despill missed them — two opaque purple pockets behind her shoulders (229px) plus dark-purple gap specks. Fix: remove magenta-hue components wherever they are (not just edges), expand into the tinted ring, feather, despill neighbours. Re-scanned all 32 heroes + 16 enemies the same way: only other enclosed pocket was Mimic's mouth (93px, removed); tiny bright specks cleaned on Sonic/Denji/Geralt/Madara. Legit pink/purple/lavender art (Kirby, Raiden, Hisoka, Gojo/Killua/Frieren hair, mushroom, bat, Frieza) untouched. Lesson: fringe checks must scan interior enclosed gaps, not just sprite edges.

## Shop, rails, Dracarys (31 Dec 2026, Joshua)

- **No buying extra picks.** Removed entirely (button, `buyPick`, `extraCost`, MP `xpick`, BAL fields). WP sinks: cards, rerolls, fusions, hero cards.
- **Heroes are shop cards.** Legend heroes appear randomly among normal offers (`{type:'hero',char,rarity:4}` in `mkItem`/`makeLoot`), never in a separate menu (Heroes button + `showLegends` deleted; Archive Heroes tab stays as reference). Card shows portrait, LEGEND badge, passive name; panel shows passive + Tag with '(unlocks at wave 5)' and the swap line. Buying uses the pick and swaps the legend into the chosen hero's place (`swapHero`: weapon/skills/levels/forks stay, +25% maxhp if replacing a non-legend, hp refilled). Price unchanged (`legPrice` 200–1600 WP). First shop after an unlock wave guarantees a hero card; otherwise ~30% third-slot roll when no relic. Locked hero cards clear if the hero joins the team. Bot scores hero cards 55.
- **Rails: old look, HD, crossing capture.** The chrome-wire ramp with gold mouth/green tips/arrows/lamps was rejected. Restored the original wooden sleepers + twin steel rails, rendered once per arena at HK× resolution (`railArt` offscreen, stamped down with smoothing in `drawRails`) so lines are crisp, not chunky. **No entry/exit indicators at all.** Mechanics: any unit whose movement segment crosses a track's entry point (within r+10, speed >40) is sucked in — no angle/speed gating (`arenaStep`, `segDist`); aim `trace` matches. Exit launch unchanged (max(rail speed,640), 1.2s `railCd` stops instant recapture on reverse tracks in Rail Yard).
- **Dracarys / Black Dread: dragon shadow only.** No dragon sprite (fx strip removed from `ICONS.fx`, coded red dragon deleted). A dark pixel dragon **shadow** swoops over the arena (under-pass silhouette, wings flap, quantised to a 2px grid; Black Dread 1.7× vs 1.25×) with fire streaks descending from its mouth onto the target line and the usual fire-line props. Mechanics unchanged.

## Menu look (31 Dec 2026, Joshua approved: "Build menus and fight panels")

Josh found the old brown pixel menus "poorly done and unpolished". He chose a hero poster style crossed with Honkai: Star Rail's panels, flat Nikke and Azur Lane buttons, and an Ananta-style logo. Do not go back to pixel fonts or notched frames in menus. The arena floor, fighters and arrow did not change.

- **Fonts** (both SIL Open Font License, embedded with a latin-ext part for names such as Zanpakutō): Source Sans 3 (`SS`) for all text, Exo 2 Black Italic (`EX`, class `.ex`) for screen titles, hero names and skill names. `Sil` and the 5x7 bitmap font are for words and numbers on the arena floor only.
- **Full screens** are `.sheet.fs`: navy with star specks, and a slab of `--c` cut on the slant (`--s1` and `--s2` are its right and left heights). Set the colour with `tint(sheet,colour)`. Text goes on the dark part or in a dark panel, never straight on a bright slab. Header: `head(overline,title,right)`. Small sheets over the game are plain `.sheet` (`info`).
- **`OWN` / `ownOf(h)`** is each hero's own colour, for the field behind their picture. `HEROES[n].col` (teal, violet, cobalt) still says whose something is. A new character needs a line in `OWN`.
- **Buttons:** `.b` is a flat white tile. `.b.go` is the one yellow main action, `.big` adds a large icon and a dark price block (`.cost`). Choices in a row (`.seg`, `.tabs`, `.fh3`) are dark, and the picked one is white. Icons are SVG symbols: `gl('dice')` draws `#g-dice`.
- **White row** = the hero whose turn it is, or who gets the card. A yellow outline = the slot that changes, or a skill you can tap.
- **Title:** `#contBtn` turns New Run white when there is a run to continue, so one yellow button remains. The logo is an SVG drawn for this game.
- **Hero pick** is two steps: tap a portrait (`data-o`) to read that hero, then Pick (`data-c`). In a room anyone can look, only the picker can pick.
- **Shop:** the open card's name, text and old and new values sit under the cards (`lootPanel`, `statRow`). On phones the fight choice shows enemy health and skills, and damage is one tap away.
- Source: the build script and approved mockups are in the project files, not in this repo. index.html is the source of truth.

## UI rules (31 Dec 2026, Joshua: "Implement to fix all ui rules")

Hold every UI change to these twelve:

1. Show each skill once, in its owner's colour, in the corners of the arena, never beside or over the fighters (Josh, 31 Dec 2026). Every icon stays visible.
2. One colour, one meaning. 3. One gold button per screen; equal choices look equal. 4. Say what a choice changes before the player pays.
5. Rarity reads at a glance. 6. Big rewards get a short moment, tap to skip. 7. Real names, no code words.
8. Text at least 12.5px on a 390px phone, contrast 4.5 to 1. 9. Press areas at least 44px on a 390px phone. 10. Whole-number pixels.
11. One screen, few words, detail on tap. 12. Gacha's polish, not its pressure: no red dots, limited-time offers or pop-up sales.

How the game does it:

- **Skill feed** (`pop`, `layoutSigns`, `drawSigns`): Josh asked for the old corner indicators back in place of signs beside each fighter. Yours sit along the bottom, enemies along the top, in the left or right corner, whichever is clear of fighters. The newest two show icon and name; older skills and relics shrink to icons. The fighter itself gets only a short ring. `pop(e,id)` takes a skill id, `tag:<hero>` or `relic:<id>`. Never add a second callout for a skill.
- **Hero numbers and enemy letters** (`miniBadge`): one small character with an outline and no box. Josh asked for them smaller and less intrusive. An enemy's letter turns red when it acts before your next hero.
- **Numbers** (`hitText`): hits on one target add up into one number. `floatText` shows a word once and picks its own colour (cream, green for gain, red for harm). The turn order strip alone says UP or DOWN. Banners choose the emptiest band.
- **Colours:** gold = press it (so Active skills too). White = selected. Green = gain. Red = enemy or harm. Heroes: teal, violet, cobalt. Skill types: Collide orange, Bounce sky, Active gold, Passive stone, Tag pink. Everything else is white or navy.
- **Rarity:** ten power tiers, five looks (`lookOf`, `stars`), shown as 1 to 5 gold stars. Legendary also has a prism label. Tiers above Legendary read "Legendary +1" and so on. Weapons sit on blue, skills on brown, relics on violet, Legends on their own colour.
- **Reveals** (`reveal(kind,id,size)`): Legends, fusions, boss relics, bought relics and new Legendary cards. Sits over the next screen, ends by itself or at a tap, mirrored to a room.
- **Pixels** (`fitArena`): `S`, `PW`, `PH` and `HK` change with the window. Never write 336 or 401, and never use `S` in rules, only in drawing.
- **Names:** `FOES` names enemies by picture; `DMG_NAME` names damage that is not a skill. Fusions opens on recipes you hold a part of.
- **Enemy fidelity (31 Dec 2026):** heroes looked HD and enemies low-def because only heroes took the `litPic`/`onHi` path (trimmed, lit, dark-edged picture drawn crisp on the hi canvas); enemies were drawn on the low-res arena canvas and upscaled chunky. All sprites are embedded 224x224 — source resolution was never the difference. `drawSphere` now sends enemies and tinted clones through the same HD path as heroes. Keep it that way for any new unit type.

- **Tag skill names (31 Dec 2026, Joshua):** character tag skills are NOT called "X Tag" anymore. Names stand alone (Spirit Bomb, Gum-Gum Slingshot, Bubble Barrier, Hundred Palms, Serious Punch, Blood Scythe, etc. — full list in `CHAR_TAG`). The pink tag glyph (`#g-tag`, `gl('tag')`) sits ahead of the name in the hero selector, shop hero cards, portrait read-out and Archive; '(unlocks at wave 5)' stays at the end of the text. The Tag class label/badge and loot [Tag] skills (Baton Pass, Fusion Dance, Senzu Bean, Helping Hand, Dynamic Entry) keep their names — none ended in "Tag".

## HD heroes, other 16 disabled (31 Dec 2026, Joshua approved)
Original 16 heroes use shaded HD sprites (saturated matte, deep hue-tinted shadows, varied poses, no weapons in sprite): ICONS.chars[0..15] are 384px WebP, white-keyed/trimmed by litPic at runtime. Reference: ball-loot-game/reference/character-reference-naruto.webp locally. Heroes 16-31 (Netero..Power) DISABLED for now: `ACTIVE=[0..15]` gates STARTERS, LEGENDS/shop hero cards, Archive, menu faces and MP pool; their CHARS/CHAR_TAG/sprite data stays intact for re-enable (widen ACTIVE). Saved runs with a disabled hero fall back to an unused starter on restore. Goku/Gojo/Kratos remain shop Legends as before.

## Menu character showcase (31 Dec 2026, Joshua)
Start-screen slanted panels (`#faces`/`.sp`) cycle every 3.4s (`faceSet`/`faceCycle`, timer set in `setMode`): a fresh set of 4 heroes drawn only from ACTIVE (the 16 HD heroes; previous set excluded, no duplicates within a set) slingshots down into the panels staggered 120ms apart — fast launch in (`.sp.drop img`/`spDrop` 0.62s), overshoot + squash/bounce settle, white flash on landing (`.sp::after`/`spFlash`, panel colour flips to the new hero at landing); NO name plates (Joshua removed them). Uses Math.random, never the seeded fight RNG (`shuffle`/`R`). Pauses when the start screen is hidden, another overlay is open, or the tab is hidden; panels are `pointer-events:none` behind the sheet so menu buttons are never blocked. `prefers-reduced-motion` disables the drop/flash.

Showcase fix (31 Dec 2026): three mobile columns equal thirds (38% wide overlapping slant, centres 16.7/50/83.3%), all faces same height (no per-column top offsets), face centred in column via per-hero `FACE_X` fraction + slant compensation in `.sp img` left calc; visually checked all 16 heroes in forced trios at 430x932.
