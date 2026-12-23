<div align="center">

# SCUM & GLITTER

**Everything down here is hungry. So are you.**

A third-person, dithered souls-like where you hatch as a tadpole at the bottom of a drowned San Francisco pond and eat your way up a living food chain.

### [▶ Play in your browser](https://bottomfeeder.vercel.app) · [⬇ Download for Windows](https://github.com/daronthedragon/scum-and-glitter/releases)

**Two versions:** the [current game](https://bottomfeeder.vercel.app) in full 3D third person, and the original [top-down Alpha](https://bottomfeeder.vercel.app/alpha) ([Windows](https://github.com/daronthedragon/scum-and-glitter/releases/tag/v0.9.0)).

![The Koi Temple in third person](media/updates/third-person-koi.png)

[![Watch the trailer](media/trailer-thumb.jpg)](https://daronthedragon.github.io/scum-and-glitter/)

**[▶ Watch the 62-second trailer](https://daronthedragon.github.io/scum-and-glitter/)** · [download the trailer (mp4)](media/trailer.mp4)

![Gameplay teaser](media/teaser.gif)

</div>

---

## Updates

Every update ships to the [browser build](https://bottomfeeder.vercel.app) and as a new Windows installer on the [Releases page](https://github.com/daronthedragon/scum-and-glitter/releases).

### v0.10.1 · 22 December 2026
- **Fixed:** faint dark rings on screen in third person, most visible during fights.
- **New trailer**, filmed in third person.

### v0.10.0 · 22 December 2026 · "Third Person"
- **The whole game is now in 3D third person.** The camera sits behind your tadpole and looks out into the world. Look around with the mouse and swim where you look, up and down included. It keeps itself out of walls, plants in the way fade out, and it rises out of the water with you.
- **Fights are framed for it.** Lock on and the camera swings in behind you with the target ahead; it pulls back for wardens and packs.
- **Aim in 3D.** The line and the tongue go where the reticle points, at any depth.
- **The top-down game lives on as the Alpha.** Play it at [/alpha](https://bottomfeeder.vercel.app/alpha) or download [v0.9.0](https://github.com/daronthedragon/scum-and-glitter/releases/tag/v0.9.0). The overhead camera is also still in Options → Controls → Camera.

![Out on the lily pads](media/updates/third-person-surface.png)
![The Cart Graveyard](media/updates/third-person-carts.png)

### v0.9.0 · 11 December 2026 · "Smooth Water"
- **The same game at any refresh rate.** Movement, dodges and hit-stop now play out identically at 30, 60, 144 or 165 Hz, and on uneven frame times. Your facing, the fishing line and spit globs are drawn smoothly between simulation steps instead of stepping at 60 Hz, and the camera follows the same curve at any frame rate. Turning jitter on high-refresh screens is 20 to 35 times lower.
- **Faster respawns.** Death to control went from about 4 seconds to under 2, and you can press any key after 0.7 s to skip the death screen.
- **Smoother zone travel.** First trips into a new zone now load in stages with frames drawn in between, so the freezes are shorter and rarer (a first trip to the Storm Drain now takes about 2 s with no freeze longer than a third of a second; longest freezes are down by about a third on the same machine). Return trips stay near-instant.
- **Fewer shader hitches.** Shadow shaders now finish warming up behind the loading screen (the Storm Drain had 16 compiling mid-play), and new shaders no longer stall the GPU with error checks on their first draw. The worst first-draw hitch fell from 230 ms to under 80 ms.
- **Adaptive quality** (Options → Graphics, on by default). If your PC can't hold 60 fps, the game quietly drops the costliest effects first (bloom, light shafts, ambient occlusion, shadow detail), then resolution in whole steps that keep the dither crisp, and brings them back when there's headroom. If you've set your own resolution, it's left alone.
- **Less garbage-collector stutter** in busy fights, from leaner creature steering, neighbour searches, audio and HUD updates.
- **Balance.** The Gilded One's health is trimmed slightly to fit the new warden norm.

### v0.8.0 · 11 December 2026 · "The Codex"
- **The Codex (B, or from the pause menu).** Every creature you've met, with a slowly turning dithered preview of its own model, where it lives, what it eats and what eats it, when it's awake, and its lore; study one (kill or eat it) to unlock its flesh, moves and afflictions. Plus every item you've found, every warden you've felled (and ascended), and every lore page and revelation, each with a completion counter. It carries into New Game+.
- **Wardens that hold their ground.** Bosses are now tuned for the level you'll actually be when you reach them, with your gear and heavy attacks counted. Mid-game wardens like the Moulting and Mother Claw hit harder, follow up faster and escalate in their second phase; the first warden, the Ravener, stays on the gentle side.
- **More late game.** The Fogline, Treatment Plant, Mission Creek and Bay Shore each gain a hidden side room, a new one-time puzzle (a departure board, a dosing order, mooring lamps, a lampkeeper's clock), a telegraphed arena fight with a strong reward (including a new tail and a new charm), extra lore tying into the ending, and a new shortcut on the Bay Shore.
- **Fewer draw calls.** Each creature's separate parts now draw as one, cutting draw calls by about a third in the busiest scenes with the same picture.
- **Steam-ready groundwork.** 72 achievements (20 new, covering every warden, the endings, crafting, world events, factions and the Night Tank), Steam Deck layout fixes at 1280x800, a better first-run graphics pick, and full store-page artwork.

### v0.7.0 · 11 December 2026 · "The Shore"
- **A real ending.** After the last warden, THE SHORE plays out in quiet painted plates that pay off the opening: the Heron's feather giving up, the climb out on wet stone with your tail shrinking each step, your first breath in the dune grass, the same two anglers from the beginning on their dock, the piece of line you kept left on the planks, the city's windows going out, and a star count that passes nine hundred and keeps going. Then 4 to 8 epilogue cards chosen from what you actually did (the brood-sac, Pale Gill, the Deacon's relics, the Grey Mass, your factions, side jobs, vows, NG+ cycle), a credits roll, and the Door into New Game+. The other endings lost their trippy overlays and got grounded scenes too.
- **Nine new creatures.** A carrier-bag jellyfish swarm in the Sump, a grate moray that strikes from pipe mouths, a slime-throwing gutter hagfish in the Storm Drain, a caution-tape worm that spits sticky shots in the Buried Creek, a coin-plated pleco that sheds Glitter in the Wishing Cistern, an exit-sign angler and its glowing comb-jelly prey in the Night Tank, dogfish packs on the Bay Shore, and a hermit crab under a chrome hubcap in the Hold.
- **Game feel.** Hits now kick the camera along the blow, crits, parries, posture breaks and warden kills get short zoom punches and slow-motion beats, the camera opens up when a pack closes in and keeps bosses in frame, zone travel and respawns get a dithered wipe, and menus snap open. All of it respects Reduce Motion and the screen-shake setting.
- **Lighter on your GPU.** Creatures small on screen now draw simplified meshes (the busiest spot in the Duck Pond went from about 780,000 triangles a frame to 350,000) with no visible popping, shadows are budgeted to the nearest large creatures, fogged-out prey skip the outline pass, and the UI stopped re-measuring itself every frame.
- **Balance.** A playtest bot ran the early game with two builds; the Storm Drain now pays a fairer wage, and the Moulting, Mother Claw and the Gilded One hit harder.

### v0.6.0 · 11 December 2026 · "Teeth That Think"
- **Smarter creatures.** Packs share aggro, spread out to flank you and take turns attacking; schools scatter and regroup; ambushers wait in cover (watch for the bubbles); hurt hunters retreat to heal and come back angry; predators hesitate when you've grown big enough to be a fight, and bolt if you call their bluff; territorial creatures puff up before they strike; scavengers steal fresh kills. Every creature now pauses and glints when it first notices you, so nothing hits you without a tell.
- **Better boss fights.** The Clog rears and slams if you hug it and gets a real phase-two beat; Mother Claw's flurry has a wind-up; the Third Rail always bites back while it glows, so you can learn it; Spin Cycle's strands shove instead of hurt; Old Spot can actually be hit now; and saving mid-choice at the Grey Mass no longer pays out its rewards.
- **Moodier zones.** Two-tone colour across the pond, drain, sump, cart graveyard, plant, creek, bay and secret zones: cool shadows under warm light (or the reverse), with rust, sodium, neon and alarm colours showing where they belong, and lifted darks so nothing is crushed to black.
- **Faster rendering.** 10 to 31 percent less render work per frame with an identical picture on High, and real Low / Medium / High presets with an automatic pick for your machine on first run.
- **Fixes.** Resting works next to grazeable algae, quick shortcuts work next to loot, cutscenes can no longer leave the game in slow motion, and more (see the release notes).

### v0.5.0 · 11 December 2026 · "Sound & Fury"
- **A real score.** Every zone has its own music: glass bells in the pond, a phrygian drain with pipe knocks, a music box in the Sump, koto in the koi temple, banjo in Mission Creek, piano and surf on the shore. Layers rise as hunters close in and fall away when you are safe; bosses get their own themes, ascended wardens a shimmering extra layer, and world events, recovered Glitter and quest choices get stings. New sounds for status effects, the flask, the forge, posture breaks and creature tells, and a cleaner mix.
- **Sharper visuals.** Creatures and wardens flash white when struck; burn, poison, rot and glue show on your own body; you breathe when idle; and particles are now crisp pixel shapes instead of dithered fuzz.
- **Landmarks and set pieces.** A capsized swan boat that rolls, a culvert roof that caves in, a seven-cart price tower that avalanches, a flooded escalator that lurches into motion, a clarifier rake that speeds up when the siren goes, a drowned houseboat, a bell buoy, and more, each with a cache. Service-hatch shortcuts loop back to shrines.
- **A new secret zone: the Night Tank.** The back of a drowned aquarium behind a cracked pane in the Koi Temple: lit viewing windows, red exit signs, and Old Spot, a leopard shark that guards a new trinket.
- **A smoother first hour.** One-time tips for every new system at the right moment, a HUD that no longer overlaps itself, a tidier pause menu with the Log and "Show the way", arrow-key and controller navigation in every menu, a shrine that fits on screen, and new UI that follows the text-size setting.
- **Fixes.** The guide trail and the charm recharge after waking at a shrine now work, and several tests that sometimes failed under load are now reliable.

### v0.4.0 · 10 December 2026 · "Deep Water"
- **Crafting.** Old Ferrule's forge now has Reinforce, Infuse and Craft tabs: upgrade gear to +5 with a clear before-and-after card, give a piece one of four infusions (Barbed for bleed, Rusted for poise damage, Glowing for more Glitter, Brined for resistances) that changes its name and its worn colour, and craft from recipes and a scrap bin. Ten materials, four of them rare catalysts that drop from creatures by type.
- **Deeper combat.** About thirty species now fight with movesets: quick jabs, lunges, sweeps, ranged spit and slams, with colour-coded tells (red means don't parry, dodge) and combos and feints on elites and late-zone enemies. New status effects: poison, burn (put it out by diving), rot (halves healing) and glue. Break a creature's posture to open a critical window, and hold heavy to use your tail gear's special move.
- **A living world.** Seven world events can roll in while you play: feeding frenzies, migrations, out-of-zone hunter incursions with a bounty, algae blooms, murk storms, low water and mating swarms. Territorial creatures chase intruders off their ground, night hunters get bolder after dark while prey hides in cover, and overhunting a species thins it out and pushes its predators elsewhere for a while. Field notes in the L log keep track.
- **Questlines and factions.** Three branching questlines with real choices: a leech matriarch's brood-sac, a runaway goldfish the Koi Court wants back, and a litter cult's relics. Four factions remember what you do: the Cup Snails, the Koi Court, the Drain Brood and the Flotsam. Standing opens a shop row, makes creatures leave you alone or rush you, unlocks a secret and earns a gift. Plus 22 new lore pages and 5 hidden search spots. Quest givers remember your choices in New Game+.
- **Endgame.** Every beaten warden leaves a Memory Pool: step in to fight it again, Ascended, with more flesh, harder hits, shorter recoveries and a new twist, for trophies and Clutch Glass. Three new challenge vows (no flask, no hooking, tougher creatures) bring the total to eight; all eight together pay x3.3 Glitter. New Game+ remixes enemy placements with three named echo elites and two cycle-only secrets. Eleven new achievements.
- The Glowsap Vial now cures poison.

### v0.3.0 · 10 December 2026 · "Teeth & Trash"
- **25 new items.** 15 pieces of gear with real effects, many worn visibly: a cracked phone screen that reflects the first hit after each rest, a vape coil that leaves a burning trail when you dodge, a lucky scratch ticket, a chopstick that crits every third hit, a swollen battery that discharges around you. Plus 6 throwables and consumables (ink bomb, soda grenade, bait lure, energy shot, glue dot, hot sauce) and 4 key items that open a locker, a buried cache, a Storm Drain shortcut and Haggle's new VIP row. Found in caches, on elites, behind puzzles, as second warden drops and on Haggle's cart.
- **Spawn animations.** Creatures now arrive the way they live: bottom-dwellers erupt from the silt, swimmers resolve out of the murk, larvae hatch from sacs, surface bugs splash down, land crawlers squeeze up out of the bank, and elites get a telegraphed entrance. Nothing can bite you or be hurt until it has fully arrived. Eaten corpses now sink into the silt.
- **Skilling overhaul.** A fifth stat, **Guile** (line damage, parry window, riposte, reel), and souls-style soft caps on every stat so four real builds work: bite, line, evasive and tank. The shrine shows exactly what the next point changes, now ▸ after.
- **A fairer game loop.** Eating pays per zone, so you reach each warden at about the level it's tuned for instead of out-levelling the early game. A new level-cost curve, a "▲ LEVEL UP" cue on your Glitter jar, a progress bar at shrines, and a "+N recovered" beat when you get your Glitter back. Die in a boss fight and your Glitter waits at the arena entrance, not mid-arena.
- **A reworked intro ending.** The fishermen are now seen the way a tadpole would see them: straight up through Snell's window, a rippling oval of dusk sky in the dark water, with two anglers on a dock, their rods bending as your brother is hauled out. The trippy eye, the hand of light and the kaleidoscope burst are gone; the hook and the snapped line land as a hard, grounded beat.
![The reworked intro: the anglers seen up through the water](media/update-0.3.0-intro.png)

- **Harder to copy.** The game's code is now obfuscated in both the browser build and the Windows build, the desktop app is locked against being run or inspected outside itself, and the installer shows a license agreement.
- **A real difficulty curve.** Every zone is now a step up from the last, ordinary creatures stay dangerous late in the game, new ranged enemies join the Fogline and the Bay Shore, elites take a fair 26 to 34 hits, and NG+ bosses scale more gently.

### v0.2.0 · 10 December 2026 · "Find your way"
- **Objective marker.** A gold diamond always points to your next goal: this zone's warden while it lives (in red), then the way onward. It shows the distance and whether the goal is above or below you, and rides the screen edge when the goal is off screen.
- **Guide trail (H).** Press H for a trail of glowing motes that flows from you toward the goal along the floor. It also appears by itself for a few seconds when you arrive in a zone, wake at a shrine or kill a warden.
- **Shading overhaul.** Surfaces now show their shape: faces turned to the sun are lit and faces turned away fall into shade, corners and contact points get soft ambient occlusion, and sunlight caustics ripple across shallow, sunlit floors.
- New options: the objective marker (always / only with H / off) under the tips settings, and the guide key is rebindable.

| Before | After |
|---|---|
| ![Before the shading update](media/update-0.2.0-before.png) | ![After the shading update](media/update-0.2.0-after.png) |

![The guide trail and objective marker](media/update-0.2.0-guide.png)

### v0.1.0 · 25 November 2026 · "Glowsap"
- **The Glowsap Vial**, a souls-style healing flask (G): 3 sips to start, refilled at glowstick shrines, +1 sip from every warden's shard, stronger with Glow Cores.
- **Difficulty rebalance.** An easier first warden (the Ravener); ordinary creatures are tougher, hit harder and are bodily bigger.
- First public showcase.

## About

You hatch in the scum of a park pond under a freeway: a speck with a tail, at the very bottom of the food chain. Beetles hunt you. Fish hunt the beetles. Herons hunt everything. Above the surface, the Hands Above drop baited hooks, sweep nets through the reeds and rain their trash into the water.

So you scavenge. A bottle cap becomes a helmet. A soda can becomes a shell. A tangle of discarded fishing line snags on your tail and becomes your weapon, your grapple and your lifeline. You eat, you gather Glitter, and the story changes you: every warden you bring down and every milestone you pass carries you into a new body.

![The Ravener](media/ravener.png)

## Features

- **Eat or be eaten.** A real food chain where every creature hunts, flees, schools, ambushes and scavenges on its own.
- **Evolve through the story.** Hatchling to tadpole to frog: every stage flips who is predator and who is prey.
- **Souls-like combat with a skill curve.** Dodge, parry and riposte. Melee follows your movement, and the line aims with the mouse.
- **The Glowsap Vial.** A healing flask you refill at glowstick shrines, made stronger with shards from bosses and hidden Glow Cores.
- **Trash is gear.** Bottle caps, cans, straws and lighters, worn visibly on your body.
- **The line.** Whip it, snag enemies, yank junk, grapple anchors, or tie two creatures together.
- **The Hands Above.** Anglers, lures and nets. Get hooked and fight the line as the fish.
- **A drowned city to explore.** The Duck Pond, the Storm Drain, the Sump, a koi temple, the treatment plant and the open Bay, plus secret zones, side quests, roaming merchants and one-time puzzles.
- **Dithered 3D.** Rendered at low resolution, with ordered dithering into a hand-tuned palette for every zone.
- **Built for every player.** Full controller support, rebindable controls, three difficulty settings, a minimap, subtitles for sound cues and colour-blind modes.

| | |
|---|---|
| ![Lily pads](media/lilypads.png) | ![The koi of the temple garden](media/koi.png) |
| ![Duck Pond gameplay](media/gameplay-duckpond.png) | ![Koi temple gameplay](media/gameplay-koitemple.png) |

![The Shore](media/shore.png)

## Controls (keyboard and mouse)

| Action | Key |
|---|---|
| Swim | W A S D |
| Rise / dive | Space / C |
| Light / heavy attack | Left / right mouse |
| Cast and reel the line (aims at the cursor) | E |
| Line whip | Q |
| Dodge (hold to sprint) | Shift |
| Parry | F |
| Lock on | Tab |
| Interact / eat | R |
| Drink from the Glowsap Vial | G |
| Equipment | I |
| Show the way (guide trail) | H |
| Big map / journal | N / L |

Everything can be rebound under **Controls & camera**. A gamepad works too.

## Status

In development, headed for Steam. The browser build and the Windows installer are playable demos and update often.

---

<div align="center">

© 2026 daronthedragon. All rights reserved. This repository holds a showcase and release builds only; the game's source code is not public.

</div>
