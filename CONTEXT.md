# Orb of Ages — context prompt for Claude

Copy everything below the line into Claude to continue development.

---

You are helping me develop **Orb of Ages**, a single-file HTML autobattler game inspired by the mobile game *Ball of Ages*, but with different mechanics that I specified. Work on the existing code; do not redesign it from scratch.

## Files

- Repository: `joshzylow/Battle-Balls` (GitHub Pages target)
- `index.html` — the whole game, self-contained (~2.5 MB because all icon/sprite art is embedded as base64 data URIs). This is the file that gets pushed and played.
- Locally (Muse workspace) there is also `index-src.html` (same game with a `__ICONS__` placeholder instead of the embedded art) and `icons.json` (the embedded art). If you only have `index.html`, edit it directly and be careful not to touch the giant `const ICONS={...}` line. If you have the source files, edit `index-src.html` and rebuild `index.html` by replacing `__ICONS__` with the contents of `icons.json`.
- Art: AI-generated anime sprite sheets, sliced into icons. 20 skill icons (5×4 sheet), 12 generic weapon icons (now mostly unused), 18 themed weapon icons + transparent arena sprites (6×3 sheet). Weapon sprites have their dark background keyed out by luminance.

## Core design (my spec — do not change without asking)

- **No classes.** Your sphere bounces around a rectangular arena and spins its equipped weapon automatically. You do not steer it.
- **Loot:** at the end of each wave you choose 1 of 3 loot cards: a **weapon** or a **stackable skill** (at least one of each is guaranteed; third is random; reroll costs 40 War Points).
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

## Current balance (after my "enemies are way too strong" correction)

- Player: 220 HP, +18 max HP and 50% heal between waves.
- Enemies: HP ≈ (34 + 22×wave) × type multiplier (tank 1.8, dasher 0.6, elite 2.4); weapon damage halved vs player weapons (elite 0.7×); count 2 until wave 4, then +1 every 3 waves, max 6; slower and weaker steering than the player.
- Wave 1 should clear in ~15s with the player around 180/220 HP. Deep-wave balance against a real stacked build is **not yet tuned** — that is open work.
- DoT must be frame-rate independent: fractional damage accumulates (`dotCarry`) and only whole points land. Do not reintroduce minimum-1-per-frame damage. Scheduled multi-hits (Stand Rush/Omnislash) run through the game tick (`G.scheduled`), never `setTimeout`, so pause/loot/game-over stop them.

## Code architecture (single script in index.html)

- `SKILLS` (20 loot skills) and `THEMED` (18 weapons); themed unique skills are registered into the `SKILL` lookup with `themedIcon`. `iconFor(id)` / `skillImg(id)` resolve icons.
- Entities are generic: player, clones and enemies share `newEntity`, `skills{}`, `counters{}`, `cds{}`, `weapon`, state timers (rubber/bankai/kaioken/phoenix/grow/burn/choke/stun). `skillLv(e,id)` = stacked levels + weapon skill level (gated for enemies before wave 3). `opponents(e)` flips by team, so every skill works for enemies unchanged.
- Triggers: `onCollide`/`onBounce` bump counters for all owned skills in that category; `triggerSkill` holds counter-skill effects; Active triggers are checked in `stepEntity`; `damage(src,tgt,amount,kind)` with kind `weapon|body|dot|hit` enforces the damage model; `kill()` handles Second Wind, Shadow Clone, Soul Harvest.
- `tick(dt)` is the simulation step; `frame()` is rAF rendering. Test hooks via URL params: `?auto` (skip start), `?wave=N`, `?loot` (force loot screen), `?sim=SECONDS` (fast-forward simulation), `?demo` (pre-stacked build + rubber world). `window.__game()` returns state.
- Canvas is 720×520 logical, responsive; UI is mobile-first portrait like the reference screenshots: War Points / Battle 1–N / coins top, Best Drop bar, arena, controls (pause, ×1/×2/×3 speed, restart, skill codex), build panel, enemy-skills panel. Loot/start/codex/game-over are fixed overlays.

## Working rules

- Vet every change after making it before showing me: render at mobile size (~430px) and desktop, screenshot-check loot/build/arena, and run a simulated wave (`?auto&sim=15`) to confirm fights resolve and loot appears. Say plainly what was not runtime-tested. Duplicated markers/buttons look unprofessional.
- Keep blurbs short and space-efficient; no duplicated information.
- Suggest/mock up first when I ask for ideas; implement when I say implement. Push to GitHub only on my explicit go, batch into as few approvals as possible, and state exactly what changed. The game file is large because art is embedded — push it as one file.
- Balance calls are mine: present numbers and options, do not silently retune beyond a fix I asked for.
- New skills/weapons should follow the same pattern: one category, counter or event trigger, cooldown, stack scaling, a visual layer that fits the priority stack, and they must work when an enemy rolls them.
