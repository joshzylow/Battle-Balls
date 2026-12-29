# Orb of Ages — context prompt for Claude

Copy everything below the line into Claude to continue development.

---

You are helping me develop **Orb of Ages**, a single-file HTML autobattler game inspired by the mobile game *Ball of Ages*, but with different mechanics that I specified. Work on the existing code; do not redesign it from scratch.

## Files

- Repository: `joshzylow/Battle-Balls` (GitHub Pages target)
- `index.html` — the whole game, self-contained (~180 KB). All art is pixel art embedded as base64 PNG in the single `const ICONS={...}` line, and the pixel fonts are embedded too. This is the file that gets pushed and played.
- Any older local `index-src.html` / `icons.json` (painted 2.5 MB art) is out of date. Start from the `index.html` in this repo. The painted originals are in git history at commit b857e8b.
- `ICONS` keys: `skills` (20, 36x36), `themed` (18 weapon cards, 44x44), `themedSprites` (18 arena weapons: held and aimed ones 44x20 pointing RIGHT, hover and thrown ones 26x26 upright). Optional keys that replace the code-drawn versions when present: `orbs` {player, normal, dasher, tank, elite}, `floors` {open, posts, bumpers, ring, spikes} (336x401), `fusions` {itkame, void, bajrang, clonerasengan, roadroller, undying} (36x36).

## Core design (my spec — do not change without asking)

- **No classes.** Your sphere bounces around a rectangular arena and uses its equipped weapon automatically. You do not steer it.
- **Loot:** at the end of each wave you choose 1 of 3 loot cards, twice: a **weapon** or a **stackable skill** (at least one of each is guaranteed; third is random; reroll costs 40 War Points).
  - A weapon replaces your current weapon (old one sold for War Points), **extends your hitbox/reach**, and **carries its own unique skill**.
  - A skill stacks levels onto your build. Higher-rarity skill loot grants +2/+3 levels.
- **Rarity:** Common → Uncommon → Rare → Epic → Legendary → Galactic → Dimensional → Celestial → Mythic → Eternal. A "Best Drop" bar unlocks higher tiers as waves climb (max tier ≈ wave/2+1), but individual rolls can still come back Common. There is pity: at least one loot card is near your Best Drop tier.
- **Skill categories** (every skill, including weapon skills, has exactly one):
  - `[Collide]` — triggered on collision with an opponent (usually after N collides)
  - `[Bounce]` — triggered on contact with a wall (usually after N bounces)
  - `[Active]` — triggered when an event occurs (death, kill, low HP, high velocity, enemy low HP, etc.)
  - `[Passive]` — always in effect
  - Skills may have cooldowns and/or counters. Counters and cooldowns are shown live on the build panel.
- **Skill effects are drawn from anime, games and movies.** Examples I specified: Gear V (One Piece), Force Choke (Star Wars), Second Wind (Sekiro).
- **Enemies spawn with skills of their own**, progressively harder: none on wave 1, then more skills at higher levels; tanks/dashers appear waves 3–4; an elite every 5 waves with 3+ skills and a better weapon. Enemy weapon unique skills only switch on from wave 3 (or for elites). Enemy skills are listed under the arena and shown as icons above enemy spheres.
- **Skills and items change how the sphere looks.** This is solved with a visual priority stack so overlapping effects stay readable:
  1. Transformation aura (only strongest shows): Gear V white rubber cloud/squash > Kaio-ken red flame > Bankai purple > Phoenix orange > Ultra Instinct silver
  2. Passive marks (max ~two): Sharingan red eye spinning on the sphere, Infinity rings orbiting, Haki red lightning
  3. Weapon sprite orbiting as the actual hitbox, plus particles/banners on triggers
  - Keep this layering when adding visuals. Never stack every effect at full opacity.

## Damage model (explicit — keep it clean)

Two distinct damage types, and the distinction is the build axis:

- **Collision damage = fixed base × impact speed.** Player base 13, clones 9, normal enemies 7, tanks/elites 10. Speed factor = relative impact speed / 260, clamped ×0.35–×1.8. Grey damage numbers. Never crits. Grow multiplies the base.
- **Weapon damage = fixed weapon damage × crit.** Speed does not affect weapon hits. Base crit 10% at ×2; Sharingan adds crit chance and multiplier. No hidden damage multipliers from other skills (Haki = knockback only, Bankai = reach/spin only, Kaio-ken = velocity only — velocity feeds collision damage).
- Skill/DoT damage is separate and scales with skill level and wave.

Velocity builds make collisions hurt; crit builds make the weapon hurt. Preserve that.

## The 20 loot skills

Collide: Force Choke (3 collides, hold nearest enemy + DoT 2s, CD 15s), Rasengan (4 collides, AoE knockback), Black Flash (chance on collide, crit explosion), Gravity Well (4 collides, pull + crush), Stand Rush (5 collides, scheduled multi-hit barrage).
Bounce: Gear V (3 bounces, rubber world 10s — walls wobble, all bounces/collisions gain velocity, CD 20s), Kamehameha (4 bounces, beam), Bankai (3 bounces, reach/spin surge 6s, CD 18s), Domain Expansion (5 bounces, slowing/burning zone 6s, CD 22s), Portal Bounce (chance to portal to opposite wall).
Active: Second Wind (revive full HP on death, once per wave per stack), Time Stop (below 30% HP, freeze opponents 3s, CD 30s), Shadow Clone (on kill, temporary clone orb), Spider-Sense (dodge burst when enemy weapon nears), Kaio-ken (at high velocity, speed surge), Phoenix Heart (first time below 50% HP: heal + burning aura).
Passive: Ultra Instinct (speed + dodge body damage), Conqueror Haki (weapon knockback), Sharingan (weapon crit), Infinity (barrier ring periodically negates a hit).

## The 18 themed weapons (each with a unique skill)

Lightsaber → Force Choke; Zanpakutō → Bankai; Super Mushroom → Grow! (grow huge, heavier collisions, heal; starting weapon); Mjolnir → Call Lightning; Excalibur → Holy Light; Keyblade → Trinity Limit; Master Sword → Skyward Strike; Buster Sword → Omnislash; Elder Wand → Avada Kedavra (opponent below 50% HP); Infinity Gauntlet → The Snap (all opponents lose % max HP); Nichirin Blade → Flame Breathing (ignite on collide); Samehada → Chakra Drain (lifesteal); Tessaiga → Wind Scar; Frostmourne → Soul Harvest (+weapon damage per kill this wave, heal); Energy Sword → Lunge; Vibranium Shield → Shield Ricochet (every bounce); Power Ring → Hard-Light Construct (periodic fist); Poké Ball → Capture! (remove non-elite below 25% HP).

Weapon stats: damage = 12 × 1.5^rarity × per-weapon multiplier × wave scaling; reach and spin are per-weapon (e.g. Buster Sword long/slow, Energy Sword short/fast); weapon skill level = 1 + rarity/3.

## Systems added 29 Dec 2026

- **Weapon stances** (`STANCE`, `stepWeapon`): held (spins), aimed (tracks and fires: Elder Wand), hover (floats, darts out: Super Mushroom, Power Ring, Infinity Gauntlet), thrown (leaves and returns: Vibranium Shield, Poké Ball). Buster Sword swings in heavy arcs, Energy Sword stabs, Mjolnir is thrown when its lightning triggers.
- **Weapon growth** (`GROW`): each hit improves one stat for the rest of the wave, 10 stacks max. Shown on the card.
- **Set bonuses** (`SETS`): 2 or 4 different skills with the same tag. The weapon skill counts.
- **Six skill slots.** A new seventh skill replaces one.
- **Fusions** (`FUSIONS`): two specific skills at level 2 merge into one and free a slot.
- **Fight choice:** normal or hard, enemies and arena shown first. Hard gives better loot and War Points. **Bosses** (`BOSSES`) every 5 waves, each with one timed attack shown by a bar.
- **Arenas** (`ARENAS`): dojo, garden posts, ice bumpers, pit, volcano spikes.
- **War Points** pay for rerolls (30, then +20 each) and weapon upgrades. A card can be locked.
- **Results screen, daily run** (seeded, same for everyone, no online leaderboard), sound effects.
- Weapon hits count as half a collide. Stunned orbs' weapons stop too. An enemy Capture deals a heavy hit instead of killing. Speed skills now raise collision damage.

## Current balance

- All main numbers are in the `BAL` object at the top of the script.
- Player: 220 HP, +40 max HP and a full heal between waves. Two loot picks per wave.
- Enemies: HP = (34 + 22×wave) × type (tank 1.8, dasher 0.6, boss 1.4), growing 14% more per wave after wave 6. Their skill and burn damage to you is halved. Weapon damage ×0.48 (boss ×0.6).
- After 60s a fight enters overtime and all damage rises, so no fight stalls.
- Simulated: wave 1 clears in ~14s at ~185 of 220 HP. A bot picking sensible loot has a median run of wave 16; a random picker, wave 5.
- Skill card rarity: +1 level (Common, Uncommon), +2 (Rare to Galactic), +3 (Dimensional and up), plus 6 max HP per rarity step. Second Wind is always +1.
- DoT must be frame-rate independent: fractional damage accumulates (`dotCarry`) and only whole points land. Scheduled multi-hits run through the game tick (`G.scheduled`), never `setTimeout`.

## Code architecture (single script in index.html)

- `SKILLS`, `THEMED` and `FUSIONS` all register into the `SKILL` lookup. `iconFor(id)` resolves icons.
- Entities are generic: player, clones and enemies share `newEntity`. `skillLv(e,id)` = levels + weapon skill level + set bonus. `opponents(e)` flips by team, so every skill works for enemies.
- Triggers: `charge()` bumps counters, `triggerSkill` holds counter-skill effects, `activeSkills` holds event triggers, `damage(src,tgt,amount,kind,label)` enforces the damage model (`weapon|body|dot|hit`), and `label` feeds the results screen.
- `tick(1/60)` is a fixed step at every speed. Anything that affects a fight must use `R()`, `rnd`, `irnd` or `choice` (seeded); `fx()` and `Math.random` are for visuals only, or daily runs stop matching.
- The arena is 560×668 logical, drawn on a 336×401 canvas and scaled up with hard pixels. Draw with `line`, `circ`, `disc`, `text` and `blit`, never smooth arcs or gradients.
- Test hooks: `?auto`, `?wave=N`, `?loot`, `?next` (fight choice), `?sim=SECONDS`, `?demo`. `window.__game()` returns state.
- Look: pixel art everywhere, one notched frame style (`.fr`), no emoji, no gradients, no rounded corners. Keep the COLLIDE, BOUNCE, ACTIVE and PASSIVE tags on every skill.

## Working rules

- Vet every change after making it before showing me: render at mobile size (~430px) and desktop, screenshot-check loot/build/arena, and run a simulated wave (`?auto&sim=15`) to confirm fights resolve and loot appears. Say plainly what was not runtime-tested. Duplicated markers/buttons look unprofessional.
- Keep blurbs short and space-efficient; no duplicated information.
- Suggest/mock up first when I ask for ideas; implement when I say implement. Push to GitHub only on my explicit go, batch into as few approvals as possible, and state exactly what changed. The game file is large because art is embedded — push it as one file.
- Balance calls are mine: present numbers and options, do not silently retune beyond a fix I asked for.
- New skills/weapons should follow the same pattern: one category, counter or event trigger, cooldown, stack scaling, a visual layer that fits the priority stack, and they must work when an enemy rolls them.
