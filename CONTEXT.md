# Orb of Ages — context prompt for Claude

Copy everything below the line into Claude to continue development.

---

You are helping me develop **Orb of Ages**, a single-file HTML autobattler game inspired by the mobile game *Ball of Ages*, but with different mechanics that I specified. Work on the existing code; do not redesign it from scratch.

## Files

- Repository: `joshzylow/Battle-Balls` (GitHub Pages target)
- `index.html` — the whole game, self-contained (~260 KB). All art is pixel art embedded as base64 PNG in the single `const ICONS={...}` line, and the pixel fonts are embedded too. This is the file that gets pushed and played.
- Any older local `index-src.html` / `icons.json` (painted 2.5 MB art) is out of date. Start from the `index.html` in this repo. The painted originals are in git history at commit b857e8b.
- `ICONS` keys: `skills` (52, 36x36), `themed` (18 weapon cards, 44x44), `themedSprites` (18 arena weapons: held and aimed ones 44x20 pointing RIGHT, hover and thrown ones 26x26 upright). Optional keys that replace the code-drawn versions when present: `orbs` {player, normal, dasher, tank, elite}, `floors` {open, posts, bumpers, ring, spikes} (336x401), `fusions` (17, 36x36, currently split halves of the two parents; replace with real icons).
- `ICONS.fx` = sprite-strip effects, optional: `{name:{src,n}}`, a horizontal strip of `n` square frames. Names: rasengan, standrush, gravity, portalblue, portalorange, phoenix, susanoo, purple, fire, tnt, web, domain, void (loops), blackflash, explosion, letitgo, sandworm (play once), twister, firestorm, pellet, blueshell (loops). Without a strip the drawn version shows.

## Core design (my spec — do not change without asking)

- **No classes.** Your sphere bounces around a rectangular arena and uses its equipped weapon automatically. You do not steer it.
- **Loot:** at the end of each wave you can **buy** 1 of 3 loot cards, **once per wave** (one pick since 30 Dec 2026), or skip the pick and save the War Points (WP): a **weapon** or a **stackable skill** (at least one of each is guaranteed; third is random; reroll costs 10 WP, then +5 each). Card price by rarity is `BAL.price`: 18, 33, 52, 74 WP and up. There is no separate weapon upgrade.
  - A weapon replaces your current weapon (the old one sells for 30% of its price). Buying the same weapon again raises it a tier, priced as the improved weapon. It, **extends your hitbox/reach**, and **carries its own unique skill**.
  - A skill stacks levels onto your build. Higher-rarity skill loot grants +2/+3 levels.
- **Rarity:** Common → Uncommon → Rare → Epic → Legendary → Galactic → Dimensional → Celestial → Mythic → Eternal. Higher tiers unlock as waves climb (the bar was removed from the screen to save space) (max tier ≈ wave/2+1), but individual rolls can still come back Common. There is pity: at least one loot card is near your Best Drop tier.
- **Skill categories** (every skill, including weapon skills, has exactly one):
  - `[Collide]` — triggered on collision with an opponent (usually after N collides)
  - `[Bounce]` — triggered on contact with a wall (usually after N bounces)
  - `[Active]` — triggered when an event occurs (death, kill, low HP, high velocity, enemy low HP, etc.) or on a timer (`every`)
  - `[Passive]` — always in effect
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
- **One turn order for everyone.** Each orb has `at`, the time until it acts; the lowest acts next (`nextUnit`, `advance`). Acting costs `delayOf(e)`: 100 for you, dashers and bosses, 200 for normal orbs, 300 for tanks and for normal orbs when more than 4 enemies are alive. Ultra Instinct lowers it. Stuns call `loseTurn` (+100, or +60 for you and bosses; the second push before acting counts half, a third nothing). `haste` (-60) is used by Kaio-ken, Flying Raijin and King Crimson.
- **Turn order strip** (`turnOrder`, `renderOrder`) replaces the enemy box in Bounce Mode: the next 8 turns, NOW first, chips slide and say UP or DOWN. Letters match the badge on each enemy; a red badge acts before your next turn. An armed Kaio-ken is already shown. Tap an enemy chip to read it.
- **Enemy turn:** the enemy pulls back, sweeps its aim and grows its arrow before it shoots (`planShot`, phase `foeAim`).
- **Weapons spin all the time, also at rest and while you aim.** Any blade hurts whoever rolls into it, so when you let go matters. Hits only count while an orb is rolling, and only between the rolling orb and an opponent. Crash damage comes only from the orb whose turn it is.
- **Turns instead of seconds:** durations are written once, in seconds. One turn is `TURN_S` (4) seconds. Text that differs is in `BTXT`. Lasting floor objects (`LASTING`) and buffs count down when their owner's side starts its turn.
- **Tap skills** (`isTap`): everything on a timer, plus Kaio-ken, Lunge, Grow! and Atomic Breath. Tap one to arm it for the next shot, one per shot. Hold any skill to read it.
- **Position:** posts, walls and blocks stop shots and blades (beams pass). Hitting several enemies with one shot adds 15% each (CHAIN). Beams pick the line with the most enemies. A launched enemy that hits another enemy slams both.
- **More enemies:** 3 at wave 1, up to 6. Numbers are the `b...` entries in `BAL`, plus `v0`, `fric` and `chain`.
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
- **Tutorial:** basic skippable 3-step banner on the first run only (`tutStep`, stored `orb.tut`): drag/aim/let go, tap GROW! to arm an Active skill, shoot with it armed. Skip button always visible; Replay tutorial in the pause menu.
- **Tap to inspect:** tapping any arena element or obstacle (`inspectAt`) opens a popup naming it, who spawned it (you / clone / enemy letter / arena) and the skill box of the skill that made it; stone blocks and posts say no skill made them. A tap is a short press with <12px movement, so it never fires a shot.
- **Floor objects** (`G.props`, `stepProps`, `drawProp`): block, tnt, portal, hole, web, fire, stand, pellet, worm, wormup, storm, breath. Anything an enemy puts down has a dashed red ring.

## The 18 themed weapons (each with a unique skill)

Lightsaber → Force Choke; Zanpakutō → Bankai; Super Mushroom → Grow! (grow huge, heavier collisions, heal; starting weapon); Mjolnir → Call Lightning; Excalibur → Holy Light; Keyblade → Trinity Limit; Master Sword → Skyward Strike; Buster Sword → Omnislash; Elder Wand → Avada Kedavra (opponent below 50% HP); Infinity Gauntlet → The Snap (all opponents lose % max HP); Nichirin Blade → Flame Breathing (ignite on collide); Samehada → Chakra Drain (lifesteal); Tessaiga → Wind Scar; Frostmourne → Soul Harvest (+weapon damage per kill this wave, heal, raises a ghoul); Energy Sword → Lunge; Vibranium Shield → Shield Ricochet (every bounce); Power Ring → Hard-Light Construct (periodic fist); Poké Ball → Capture! (a normal enemy below 25% HP fights for you for 10s).

Weapon stats: damage = 12 × 1.5^rarity × per-weapon multiplier × wave scaling; reach and spin are per-weapon (e.g. Buster Sword long/slow, Energy Sword short/fast); weapon skill level = 1 + rarity/3.

## Systems added 29 Dec 2026

- **Weapon stances** (`STANCE`, `stepWeapon`): held (spins), aimed (tracks and fires: Elder Wand), hover (floats, darts out: Super Mushroom, Power Ring, Infinity Gauntlet), thrown (leaves and returns: Vibranium Shield, Poké Ball). Buster Sword swings in heavy arcs, Energy Sword stabs, Mjolnir is thrown when its lightning triggers.
- **Weapon growth** (`GROW`): each hit improves one stat for the rest of the wave, 10 stacks max. Shown on the card.
- **Set bonuses** (`SETS`): 2 or 4 different skills with the same tag. The weapon skill counts.
- **Skill slots.** 2 in waves 1 to 4, then +1 every 4 waves (3 from wave 5, 4 from wave 9) up to 6, for the player and enemies (`slotsAt`). The weapon's own skill does not use a slot. When slots are full a new skill replaces one, and more cards offer skills you own or can fuse.
- **Fusions** (`FUSIONS`, 17): two specific skills at level 2 merge into one and free a slot. The two parts are never offered again (`spent()`).
- **Fight choice:** normal or hard, enemies and arena shown first. Hard gives better loot and War Points. **Bosses** (`BOSSES`) every 5 waves, each with one timed attack shown by a bar.
- **Arenas** (`ARENAS`): dojo, garden posts, ice bumpers, pit, volcano spikes.
- **War Points** come from kills and wave clears, and pay for loot cards and rerolls. Fusing is free. A card can be locked.
- **Results screen, daily run** (seeded, same for everyone, no online leaderboard), sound effects.
- Weapon hits count as half a collide. Stunned orbs' weapons stop too. An enemy Capture deals a heavy hit instead of killing. Speed skills now raise collision damage.

## Current balance

- All main numbers are in the `BAL` object at the top of the script.
- Player: 220 HP, +45 max HP and a full heal between waves. **One loot pick per wave** (30 Dec 2026); balance compensates with cheaper cards/rerolls, enemy HP slope 19 and late growth 1.10 (was 22 / 1.15), Bounce enemy HP ×1.35 and damage ×0.8 (was 1.5 / 0.85), and skill slots every 4 waves.
- Enemies: HP = (34 + 22×wave) × type (tank 1.8, dasher 0.6, boss 1.4), growing 15% more per wave after wave 6. Their skill and burn damage to you is halved. Weapon damage ×0.48 (boss ×0.6). The old extra opponents became strength: `crowd` in `genFight`, tuned with `BAL.foeHp` and `BAL.foeDmg`.
- After 60s a fight enters overtime and all damage rises, so no fight stalls.
- Simulated: wave 1 clears in ~14s at ~185 of 220 HP. A bot picking sensible loot has a median run of about wave 15; a random picker, about wave 5.
- Skill card rarity: +1 level (Common, Uncommon), +2 (Rare to Galactic), +3 (Dimensional and up), plus 6 max HP per rarity step. Second Wind is always +1.
- DoT must be frame-rate independent: fractional damage accumulates (`dotCarry`) and only whole points land. Scheduled multi-hits run through the game tick (`G.scheduled`), never `setTimeout`.

## Code architecture (single script in index.html)

- `SKILLS`, `THEMED` and `FUSIONS` all register into the `SKILL` lookup. `iconFor(id)` resolves icons.
- Entities are generic: player, clones and enemies share `newEntity`. `skillLv(e,id)` = levels + weapon skill level + set bonus. `opponents(e)` flips by team, so every skill works for enemies.
- Triggers: `charge()` bumps counters, `triggerSkill` holds counter-skill effects, `activeSkills` holds event triggers, `damage(src,tgt,amount,kind,label)` enforces the damage model (`weapon|body|dot|hit`), and `label` feeds the results screen.
- `tick(1/60)` is a fixed step at every speed. Anything that affects a fight must use `R()`, `rnd`, `irnd` or `choice` (seeded); `fx()` and `Math.random` are for visuals only, or daily runs stop matching.
- The arena is 560×668 logical, drawn on a 336×401 canvas and scaled up with hard pixels. Draw with `line`, `circ`, `disc`, `text` and `blit`, never smooth arcs or gradients.
- Test hooks: `?auto`, `?wave=N`, `?loot`, `?next` (fight choice), `?sim=SECONDS`, `?demo`. `window.__game()` returns state.
- Screens: the fight and the loot screen each fit one phone screen with no scrolling, checked at 360x600, 390x664 and 430x932. Loot cards say NEW WEAPON or WEAPON UP (blue, round icon) and NEW SKILL, SKILL UP or SWAP SKILL (purple, square icon). Everything is tappable, and the build row is patched in place (never rebuilt each frame) so taps are not lost.
- **Who fired what** (`pop`, `drawPops`, `drawFeed`): green is you, red is an enemy, everywhere. A trigger shows a named label (yours at the bottom of the arena, enemy ones at the top), a ring and framed icon on the orb, a flash on its slot or enemy card, and a different sound for each side.
- **Boxes:** every explanation is split into labelled boxes (`box`, `skillBox`): what changes, the skill (header in its tag colour with trigger and cooldown, shown as "12s CD"), combos, set bonus, fusion. Do not go back to loose paragraphs.
- Look: pixel art everywhere, one notched frame style (`.fr`), no emoji, no gradients, no rounded corners. Keep the COLLIDE, BOUNCE, ACTIVE and PASSIVE tags on every skill.

## Working rules

- Vet every change after making it before showing me: render at mobile size (~430px) and desktop, screenshot-check loot/build/arena, and run a simulated wave (`?auto&sim=15`) to confirm fights resolve and loot appears. Say plainly what was not runtime-tested. Duplicated markers/buttons look unprofessional.
- Keep blurbs short and space-efficient; no duplicated information.
- Suggest/mock up first when I ask for ideas; implement when I say implement. Always push finished, tested changes to main without asking first, and state exactly what changed. The game file is large because art is embedded — push it as one file.
- Balance calls are mine: present numbers and options, do not silently retune beyond a fix I asked for.
- New skills/weapons should follow the same pattern: one category, counter or event trigger, cooldown, stack scaling, a visual layer that fits the priority stack, and they must work when an enemy rolls them.
