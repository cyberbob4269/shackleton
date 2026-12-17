# Shackleton

<img src="media/00-earthrise-banner.jpg" alt="Unreal Engine 5.8 view across the Tycho near-patch: rocky foreground, pale crater hills, and Earth just above the rim" width="100%">

*Earth over the rim of Tycho. Unreal Engine 5.8, Tycho v8 EarthRise camera. Terrain from NASA LRO LOLA and a 2 m LROC NAC model; Earth is NASA Blue Marble (public domain). This is the top image for the showcase.*

An independent fan tactics game, named for the lunar south pole crater, inspired by [Julian Gollop](https://en.wikipedia.org/wiki/Julian_Gollop)’s *Rebelstar* (Firebird, 1986). Built in the open with [Grok Build](https://grok.com/) and Grok Bot.

This repository is a public showcase of work that is already running: a playable C++ (raylib) turn-based beta, Unreal Engine 5.8 test scenes of real lunar ground, a first-person greybox of Moonbase Delta on Shackleton’s Connecting Ridge, and (since 7 December 2026) a first-person duel test in that base: a laser rifle against one AI Defender, and (since 8 December 2026) two ISAAC computer cores you can blow up. Since 10 December 2026 the Defender you fight is a proper 3D character model instead of a stand-in. Since 11–13 December 2026 you start out on the lunar surface facing the base, with Earth low on the horizon, a crawler droid on the Defenders' side, and three vehicles you can drive. Since the later part of 13 December a lift takes you about 4.6 km down the crater wall to a dark, lamp-lit floor. On 16 December the outside of the base got rocks on the approach, a fitted outer skin and work lights over the entrances. It is not a store page, and it is not a finished game.

## Fan-project disclaimer

Shackleton is an independent fan project **inspired by** *Rebelstar*. It is not affiliated with, endorsed by, or licensed by Julian Gollop, Firebird, or any owner of the original game. It is not an official remake, remaster, or sequel.

No original *Rebelstar* assets are used: no box art, no Spectrum screens, no original music, and no maps taken from the 1986 game. The tactics rules (raiders assault a moon base, defenders hold it, the raiders win by destroying the base computer) are a tribute to that 1986 design, implemented from scratch.

The Unreal greybox follows the outline of Moonbase Delta. That layout was traced by hand from a **fan-made** map published on CPC-Power, credited below as a layout reference, not as an official source.

Early playable builds were titled “Rebelstar — Moonbase Delta” on the title screen. A later working title was Moonbase Alpha. The public project and this repository are called **Shackleton**, after the crater where the later Unreal scenes are set.

## What is real and working today

### A playable C++ beta (raylib)

A Grok Build cloud agent wrote a lean C++ turn-based game using [raylib](https://www.raylib.com/). On Windows it runs as a standalone program. You can play raiders or defenders, watch the AI, or sit both sides at one keyboard (hotseat).

- Figures got an armour pass (helmets, visors, chest plates) so the two sides stay readable from a high camera: magenta for raiders, cyan for base security.
- A direct two-player link was added: one PC hosts, the other joins by IPv4 address, over TCP. No account and no paid server. That link has been tested with a host and a guest on the same machine. A match between two separate houses has not been played yet.
- The rules (movement, shots, line of sight, fog of war, AI, saves) sit apart from the picture, so the look can change without rewriting the fight.

The Windows build is a private drop for now, not a public download.

### Realistic moon test scenes (raylib, then Unreal Engine 5.8)

The beta’s first rooms sat on a flat floor. The next question was whether the ground could be a real crater.

- A raylib test placed a small pad on **Tycho**, using NASA LRO LOLA altimetry.
- Grok Bot then drove **Unreal Engine 5.8** through Python, in an already-open editor, and built a series of Tycho scenes (v5–v8): LOLA for the wide crater, a 2 m LROC NAC terrain model for the ground underfoot, Poly Haven CC0 rocks and regolith, and NASA public-domain Apollo lander and astronaut models. The v8 EarthRise shot at the top of this page is from that pass.
- The same pipeline was used for **Shackleton crater** at the lunar south pole, on NASA PGDA polar DEMs plus a 5 m Connecting Ridge DEM. Two lighting passes were kept on purpose: an accurate low-sun version (v1) and a brighter “poster” version (v2, sun a little higher, with a fill light in Earth’s direction that is stronger than real earthshine). The crater floor stays in shadow in both. Later work, including the greybox, uses the poster pass.

These crater maps started as test scenes and screenshots. They are not a finished first-person game.

### MoonbaseRidge greybox (v1)

A first-person greybox of **Moonbase Delta** now sits on a plinth on Shackleton’s Connecting Ridge, just east of the Apollo lander, in the Unreal map `MoonbaseRidge`. It is a file copy of the Shackleton v2 (poster lighting) scene, with the base added on top. The terrain itself was not edited.

What is in this v1, as laid out and shot on 7 December 2026:

- The base is about **112 × 69 m** inside the outer wall (one square on the source map = 1.5 m). Walls are 3.5 m high; corridors are 3 m wide.
- Rooms, corridors, airlocks and a 20 m landing pad (yellow rim) under the existing lander, which stands in as the raiders’ drop ship. A walkway runs from the pad to the main airlock.
- **PlayerStart** is on the pad, between the lander and the airlock, facing the base. The map is set to a first-person game mode.
- Invisible guard walls ring the plinth, the pad and the walkway, because the ridge terrain mesh has no simple collision. You can walk the base, the pad and the walkway; you cannot step out onto the bare crater. When v1 was shot, no play-testing had been done (see the later notes below).
- Some rooms follow the fan map closely (the outline, the main airlocks, mess hall, rover bay, ISAAC block, hydroponics, dormitory, and the defence-laser domes). Some uses are guesses, because the source map has no labels. A few features are not modelled yet (for example a Droid Mend module, and working security-door or laser logic).

### Later on 7 December 2026: Rover Bay, Stage One Makeover, and a duel test

All of this is in the same `MoonbaseRidge` map, built by Grok Bot driving the Unreal Engine 5.8 editor through Python. Pictures are in the timeline below (steps 16–25).

**Rover Bay mood lighting (four passes, v1 to v4).** The garage bay got smoke haze, steam from floor vents and a lit vehicle. After Scott's first walk in Play-in-Editor, the brief changed to dark and mysterious with one red buggy. In the final v4 pass, all the red light in the bay comes from that one buggy: a roof beacon set to rotate, two headlights and a pulsing glow underneath (the rotation and pulse only run in Play, and still need Scott's hands-on check). The amber beacons and wall strobes from v1 are switched off. Honest notes:

- The haze and steam are mesh-based fakes (see-through layers and scrolling planes). They are not real volumetric fog, and there is no Niagara particle system yet.
- Early passes left invisible collision on some effect meshes, which blocked the doors in Play-in-Editor. That was fixed in v3. After the v4 exposure change, a scripted Play-in-Editor walk from the PlayerStart through the garage door, across the bay, into the corridor and back still completed.
- v4 also matched the bay's brightness to what the real in-game camera sees. Earlier pictures came from scene-capture renders, which showed the scene darker than the game does.

**Stage One Makeover.** A first pass at a proper look across the base (the Rover Bay and ISAAC core rooms were left as they were):

- Gunmetal panelled walls, darker ceilings and floors, and yellow-and-black hazard stripes on door frames and the landing-pad ring.
- Retuned room and corridor lights: pools of light with dark gaps in the corridors, amber in the airlocks, red and amber emergency lamps on corridor ceilings, and two flickering faulty lights.
- A fix for light leaking through walls. Most room and corridor lights had shadows switched off, so they lit straight through walls. They now cast shadows.
- Detail: wall ribs, pipes, cable runs, floor grates, crates, lockers, and room signs with sector numbers.
- Red (defender) and blue (raider) laser bolts as simple Blueprints, with looping demo shots in two corridors.

Checked with real Play-in-Editor screenshots before and after, and a scripted walk (16 of 16 waypoints). One known side effect: the Rover Bay and ISAAC room now read darker than before, because less light bounces in from the darker walls.

**Duel test: a gun and one smart Defender.** A first playable fight in the base:

- A first-person blue laser rifle with a crosshair and muzzle flash. Hold to fire 5 shots a second. Bolts hit walls with a flash and sparks.
- Hold Ctrl to sneak: slower, and your footsteps go silent.
- One AI Defender that patrols room to room on a navmesh. It hears your shots (up to 35 m) and your running (up to 9 m), and sees in a 70° cone. It hunts you at range and fires 3-round red bursts whose aim tightens the longer it watches you. When badly hurt, it runs to cover once.
- Health, death and respawn for both sides, with a HUD line for HP, Defenders down and deaths. A new Defender appears 10 seconds after one goes down, far from the player.

What was checked: the shots, hits, hearing, sight, cover, deaths and respawns all showed up in the editor log in real Play-in-Editor runs. Honest limits:

- The test shots were fired by script. Scott then played the duel by hand on 8 December 2026 (see below).
- The on-screen HUD text does not show up in the screenshots, so it was checked from logs only.
- The fight logic currently runs as an editor-side Python script. It will not exist in a packaged game until it is ported into proper game code.

### 8 December 2026: hands-on play, and destructible ISAAC cores

**First hands-on play.** Scott played the duel himself in Play-in-Editor. His HUD read **HP 100 · Defenders down 4 · Deaths 0**, and his verdict was: *"The game is amazing I cant stop playing it."* He then asked how to destroy the ISAAC core, which led straight to the next feature.

**Destructible ISAAC cores (built 8 December, about 16:52–17:30 UK time).** Both ISAAC cores can now be destroyed with the blue rifle. Pictures are steps 26–31 in the timeline.

- Each core takes 6 hits from the player's bolts (130 HP, 25 per hit). The Defender's red bolts don't hurt it.
- It gets angrier as it weakens: at two-thirds health the glow pulses deeper red; at one-third it flickers hard and throws sparks.
- On destruction: a white flash with a shadow-casting flash light, sparks, and the core replaced by a scorched, glowing stump. 34 pieces of debris (casing shards, circuit boards, cables, canisters, embers) are thrown out and stay where they land, with scorch marks, smoke and a smouldering glow left behind.
- The Defender hears a core being hit from up to 65 m away, rushes to guard it, and shoots the player if it sees them.
- A HUD shows both cores' health. When both are gone, a **MISSION COMPLETE** banner appears.
- Every new Play session resets both cores.

What was checked: in real Play-in-Editor runs, six scripted bolts took each core through every stage to destruction, the Defender came to guard and fired, the banner appeared, and a fresh session after a full wipe brought both cores back. Honest limits:

- The test bolts were fired by script through the same fire function the mouse button uses, not by real clicks.
- The debris follows scripted arcs with bounces, not real physics, and there is no sound yet.
- Like the duel, the core system is an editor-side Python script, so it won't exist in a packaged game until it is ported into proper game code.

**A crash, and nothing lost.** A graphics (D3D12) crash on 7 December made the editor reopen an old sample map. The project now opens straight onto `MoonbaseRidge`, and the duel and cores are set to install themselves each time the editor starts.

### 10 December 2026: a real Defender model

The Defender in the duel used to be a stand-in figure. It is now a proper 3D character, built from a concept image. Pictures are steps 32–33 in the timeline.

- **Version 1:** Grok Bot generated the model in [Tripo](https://www.tripo3d.ai/) from the concept image, then rigged and exported it: dark gunmetal armour with a red visor and red stripes, about 25,000 triangles, 2K textures, 180 cm tall, with Unreal Mannequin bone names.
- **Version 2:** a Cursor cloud agent cleaned it up. The rifle is now its own piece that sits in the right hand, the body is in the standard Mannequin pose (so Unreal's stock animations can be fitted later), and the armour detail and red glow are cleaner.
- Grok Bot imported version 2 into Unreal into its own folder, after a full backup of the project, and swapped it in as the enemy in the duel test.

Honest limits:

- It has no animations yet, so it glides around stiffly with the rifle at its side, and its red bolts come from near its hand rather than the gun barrel.
- It came into Unreal facing sideways and was turned 90° on the mesh to face forward.
- A hands-on fight against the new model is still to come.

### 11–13 December 2026: out on the surface, three vehicles, and a crawler droid

Over three days a Cursor agent (Grok Build) drove the Unreal Engine 5.8 editor through Python, with Grok Bot coordinating and Scott play-testing and setting the brief. Everything below was checked in Play-in-Editor and is backed by screenshots. Pictures are steps 34–41 in the timeline.

**The Defender and its crawler droid (11–12 December).**

- A second, gunless Defender was made in [Tripo](https://www.tripo3d.ai/) from a new image and rigged to Unreal's Mannequin skeleton. The rifle is now a separate piece in its right hand.
- A new **Defender Droid**, a tracked "crawler" maintenance robot, fights on the Defenders' side. It has a cutter tool for close range and a short pulse attack, finds its own way round the base (pathfinding), and moves at about 220 cm/s. When it is destroyed, its wreck stays behind, still solid, so it can block a corridor and soak up fire.
- The Defender is smarter about it: while the crawler is alive it holds back at range (roughly 19–36 m) and only closes in when the crawler is ahead of it or dead.

**Out on the surface (11–12 December).** The Defender, the crawler, a drivable buggy, a combined living quarters / medibay and the hydroponics bay were saved into the map. You now start out on the surface facing the base. A flat collision deck, textured to match the rock, sits under the base so you no longer fall through gaps in the ground. Walking into every airlock, a full buggy loop round the base, and getting out on solid ground were all tested.

**Driving (12 December).** Walk up to a vehicle and press E to get in, and E again to get out beside it. While driving, a follow camera sits behind and above, with mouse-wheel zoom. Getting out was tested at the far corners of the map.

**The look (12–13 December).** The sun was lowered to about 9.5° above the horizon, with one large Earth (continents and clouds) low on the opposite horizon. Earth was then moved about 20 km out, where it spans roughly 38° of sky, so it stays behind the horizon and does not shift as you move. The ground was toned down to a duller grey. Honest note: this is a crater rim with a low sun, in the spirit of Shackleton. It is not an accurate model of Shackleton itself.

**Scott's own vehicles and base kit (12–13 December).**

- Scott made a white six-wheel planetary rover in Tripo Studio. It was imported at about 3.2 m long, sits in the hangar, and can be driven.
- Scott's armoured truck, also made in Tripo, was re-imported from a clean textured model with all six wheels on. It is drivable and parks by the lander.
- Base kit pieces made in Tripo are in the map: an airlock kit, an ISAAC rack, a crawler wreck and hydroponics trays. The hydroponics bay is now laid out in straight rows with walkways.
- Three vehicles are spread round the base: the cage hauler east of the apron, the rover by the main airlock and the lander, and the truck to the west. All three drive nose-first, and you can get out of each one and shoot straight away. Fixes for the rifle after getting out, and for getting out of the hauler, were checked with screenshots.
- The map is saved, with backups taken first.

Honest limits:

- The truck's wheels do not yet visibly spin or steer in screenshots. The body drives correctly.
- Neither the Defender nor the crawler has proper walk or attack animations yet.
- The larger fight (several Defenders and droids against you) has not been built yet.
- Scott has not yet said whether the crawler's latest movement feels right in his own play.

### 13 December 2026 (later): a lift down into the crater, purple grow lights, and fixes

Later on 13 December Grok Bot carried on in the Unreal Engine 5.8 editor, with Scott play-testing and setting the brief. Everything below was checked in Play-in-Editor test runs and screenshots, and the map was saved with a backup taken first each time. New pictures for this part are still to come.

- **A lift down into the crater.** A silver lift cabin stands at the edge of the base deck. Walk up to it and press E (a "PRESS E TO RIDE THE LIFT" sign hangs above it). In testing, the cabin rode about 12 km of track, about 4.6 km down the crater wall, in 90 seconds, and set the player down safely on the floor. Stepping off the edge of the deck now kills you and sends you back to base.
- **A dark crater floor.** Down on the floor there is no sunlight. It is lit only by pools of light from safety lamps, with black between them, and your torch throws a clear pool of its own.
- **Purple grow lights in hydroponics.** The light bars built into the hydroponics racks now glow violet UV, the white ceiling lights are off, and the plants and floor sit in purple pools, with a light haze in that room only. The core status now shows once on the HUD instead of twice.
- **Fixes after Scott's play-test.** Ending Play while still in the Moon Buggy left the game thinking you were still driving, so the rifle and the lift ignored you. The game now clears that every time Play starts. The script that builds the invisible boundary walls was also closing the gap to the causeway each time. It now leaves both gaps open (the causeway and the lift), and a test walk went from the airlock all the way onto the Eagle's landing pad.

Honest limits:

- The ice on the crater floor still reads as plain white, and the mist down there is barely visible. Both need another pass.
- The haze in hydroponics is thinner than Scott's reference.
- The rifle test after the fix fired through a test switch, not a real mouse click. Scott's own play-test is still to come.
- The platform floor by the lift still looks too bright in daylight.

### 16 December 2026: a cleaner approach, a fitted outer skin, work lights, and a splash page

On 16 December Cursor agents (Grok Build) worked in the Unreal Engine 5.8 editor on the outside of the base, with Grok Bot coordinating and Scott setting the brief. Each change was saved to the map after a fresh backup, and checked in screenshots from the editor.

- **The Apollo set pieces are gone.** The NASA lunar module, the astronaut, the circular landing pad and the ring around it were removed from the map, and a check afterwards found none of them left. The walkway by the airlock, the ring of guard posts and the separate Eagle pad stay.
- **Rocks on the approach.** Fifty-two Poly Haven moon rocks now sit on the ground in front of the base, kept clear of the walk to the airlock. The ground was dimmed to a darker regolith, and the crater rim was left as it was.
- **A fitted outer skin.** A new outer shell, about 73 m by 118 m, follows the base's stepped outline, so the outside reads as one built structure rather than separate blocks. The main airlock, its sign and the open rover bay stay visible through it, and the old block frames were taken off the map.
- **Work lights.** Spotlights now hang over five of the airlocks and the garage, each with a small warm status light below, so the entrances stand out against the dark ground.
- **A splash page.** The game now has a simple public page, [Rebelstar Moonbase Alpha](https://rebelstar-moonbase-alpha.vercel.app), with a 30-second film over Shackleton that only plays when you press it. There is no download on it yet.

Honest limits:

- These passes were checked in editor screenshots, not in a full play session.
- The ground in front of the base still looks lighter than real regolith, and the style of the airlocks is still being chosen.
- A squad fight (you and a robot companion against five Defenders and two robots) is being built, but it is not playable yet: in testing the attacking side still stalls in round 2.

### Direction and in progress

- **Direction (decided 7 December 2026):** the Moonbase Alpha game will run in Unreal Engine as a **first-person shooter with an AI squad and a tactical pause**. That is the plan; the squad and the tactical pause are not built yet. The duel test above is the first step.
- **Battle design in progress:** a design for the full raid on the ridge base is being written. It is a design, not a built feature.
- A public build diary, showing the early versions as well as the later ones, is being drafted. Nothing is posted until it is approved.
- Longer hands-on play sessions are still to come.

## Built with Grok Build and Grok Bot

This project is also a diary of building with Grok.

I run **Netwrx Solutions**, a one-person business in Dundee. Day to day I use a team of Grok Bots for the actual work of that business: operations, sales, jobs, social drafts and bills. On the side, a Grok Build cloud agent wrote the C++ beta, and Grok Bot drove the Unreal editor through Python to place real NASA ground, rocks, a lander and an astronaut, compare lighting passes, and lay out this greybox.

The point of this page is to show that work in the open, including the early, rougher versions.

## Progress, in pictures

### 1. The first grid

A 2D prototype: a small map, action points, and a computer core to reach.

![Top-down grid prototype of the moon base, with ISAAC marked in cyan and units as coloured circles](media/01-milestone1-grid.png)

### 2. A high 3D view

The same fight, lifted into a small 3D diorama so the grid stays readable from above.

![Isometric 3D raid in the C++ beta, low-poly figures on a dark floor with fog of war](media/02-beta-raid.png)

### 3. Armour you can read

Helmets, visors and chest plates, still simple on purpose. The title screen from this pass still used the earlier on-screen name.

![Title screen of the C++ beta: armoured troopers, a tripod droid, and the online menu](media/03-armour-title.png)

### 4. Two players, no account

One PC hosts, the other joins. Hotseat stayed on the title screen.

![Direct-link join screen: host a raid or join a raid by IPv4 address, no account](media/04-online-join.png)

### 5. A real crater, first in raylib

Tycho, from NASA LRO LOLA (118 m samples). A low “hero” camera, a simple pad, and Earth in the sky.

![Raylib test: a simple lander pad and figure on the rim of Tycho, Earth in a black sky](media/05-raylib-tycho-hero.jpg)

### 6. First look in Unreal (Tycho v5)

The same LOLA ground, now in Unreal Engine 5.8, side-lit. This was the first Unreal pass that was worth showing.

![Unreal Tycho v5, hero camera: wide crater terrain under a low sun](media/06-unreal-v5-hero.jpg)

### 7. Ground underfoot (Tycho v7)

A 2 m LROC NAC terrain patch, CC0 rocks, and a camera about 1.5 m up.

![Close Unreal view of Tycho regolith and rocks, long shadows on detailed ground](media/07-unreal-v7-close.jpg)

### 8. Earth over the rim (Tycho v8)

The EarthRise camera from the Tycho v8 realism pass — the same frame used as the banner at the top of this page.

![Unreal Tycho v8: rocky foreground, pale crater hills, and Earth just above the rim](media/00-earthrise-banner.jpg)

### 9. Shackleton, poster look

The lander and astronaut moved to the Connecting Ridge at Shackleton, lunar south pole, with the brighter lighting pass.

![Unreal Shackleton v2: astronaut and Apollo lander on the ridge, Earth low in a black sky](media/09-shackleton-v2-earthlow.jpg)

### 10. Lighting, before and after

Left: accurate v1, sun 1.65° up, almost no fill. Right: poster v2, sun 5° up, with a fill from Earth’s direction. The floor of the crater stays black. The greybox uses this poster pass.

![Side-by-side Shackleton EarthLow cameras: dark accurate lighting on the left, brighter poster lighting on the right](media/10-shackleton-compare-earthlow.jpg)

### 11. Moonbase Delta, from above

The v1 greybox on the ridge, roofs hidden, with room labels. Layout traced from the CPC-Power fan map. The lander on the left is the raiders’ drop ship.

![Overhead labelled plan of the Moonbase Delta greybox on Shackleton’s Connecting Ridge](media/11-moonbase-tactics-labelled.jpg)

### 12. The base beside the lander

Same map, low view: the greybox on its plinth, the 20 m pad, the lander, and an astronaut. Poster lighting.

![Hero view of the greybox base beside the Apollo lander on the landing pad](media/12-moonbase-hero.jpg)

### 13. Out through the main airlock

From the entry hall, through the yellow-framed main airlock doors, toward the pad and lander.

![View through the yellow-framed main airlock toward the landing pad](media/13-moonbase-airlock.jpg)

### 14. A corridor at eye height

The 3 m west corridor, with ceiling lights every few metres.

![Eye-height view down a lit greybox corridor](media/14-moonbase-corridor.jpg)

### 15. The ISAAC core

The main computer chamber: a glowing core on a plinth, with four terminals.

![Greybox interior of the ISAAC core room, glowing cylinder on a plinth](media/15-moonbase-interior.jpg)

### 16. Rover Bay, from outside the garage (7 Dec 2026, v4)

A real Play-in-Editor view from the apron outside the garage door. The red light comes only from the one buggy. The haze is a mesh-based fake, not real volumetric fog.

![Dark rover bay seen from outside the garage door, one buggy lit red from beneath](media/16-rover-bay-outside-garage.jpg)

### 17. The red buggy (7 Dec 2026, v4)

Inside the bay, beside the buggy with the red roof beacon, red headlights and red under-glow.

![Inside the dark rover bay, red glow under and around one buggy](media/17-rover-bay-red-buggy.jpg)

### 18. Stage One Makeover, before and after (7 Dec 2026)

Left: the base before the makeover. Right: after. From top to bottom: outside, Rover Bay, the long corridor, ISAAC core, mess hall, lobby, hydroponics. Real Play-in-Editor camera shots.

![Before-and-after sheet of seven views of the moon base, plain grey on the left, darker gunmetal and coloured lighting on the right](media/18-makeover-s1-before-after.jpg)

### 19. The long corridor after the makeover

Gunmetal walls, hazard-striped door frames, pools of cool light, a red emergency lamp, and a red demo laser bolt in flight.

![Dark gunmetal corridor with red emergency light and a red laser bolt in flight](media/19-makeover-s1-corridor.jpg)

### 20. Outside, after the makeover

Hazard stripes on the landing-pad ring and the garage frame, with a sector sign over the door.

![Exterior of the base with hazard-striped pad ring and garage door frame](media/20-makeover-s1-outside.jpg)

### 21. Hydroponics, after the makeover

Before, this room was almost white. Now it has pools of light and darker floors.

![Hydroponics room with green planting beds under pools of light](media/21-makeover-s1-hydroponics.jpg)

### 22. Duel test: the rifle (7 Dec 2026)

The first-person blue laser rifle, firing down the long corridor.

![First-person view of a blue laser rifle firing a bolt down a corridor](media/22-duel-fp-firing.jpg)

### 23. The Defender fires back

The red-lit AI Defender has spotted the player and is firing red bolts up the corridor.

![First-person view down a red-lit corridor as the Defender fires red bolts at the player](media/23-duel-defender-firing.jpg)

### 24. A hit on the Defender

A blue bolt lands on the Defender (25 damage of its 100).

![Blue flash where the player's bolt hits the Defender down the corridor](media/24-duel-hit-on-defender.jpg)

### 25. Defender down

The red burst when the Defender is killed. Another one appears 10 seconds later, far from the player.

![Red burst in the corridor as the Defender goes down](media/25-duel-defender-down.jpg)

### 26. Scott's own play-test (8 Dec 2026)

Scott's screenshot from his first hands-on session: rifle aimed at the ISAAC core, HUD reading HP 100, Defenders down 4, Deaths 0.

![Unreal editor in Play: a dark room with the blue rifle aimed at a red glowing ISAAC core; the HUD reads HP 100, Defenders down 4, Deaths 0](media/26-playtest-hud-at-core.jpg)

### 27. ISAAC core damage stages

Intact, first hit, stage 1 (angrier, 62%) and stage 2 (critical, 23%).

![Four-panel sheet of the ISAAC-1 core: intact, a blue impact flash, a deeper red glow, and a bright flickering red core with sparks](media/27-cores-damage-stages.jpg)

### 28. The core goes up

Flash, debris flying out, debris falling, and the settled wreck.

![Four-panel sheet of the core being destroyed: a white flash ball, debris and sparks flying, debris falling, and a scorched glowing stump with debris around it](media/28-cores-destruction.jpg)

### 29. What's left

The ISAAC-1 room after destruction: a scorched stump, scorch marks and debris across the floor. The HUD tracks both cores.

![Dark room with a glowing scorched stump on the plinth and debris scattered across the floor; HUD reads ISAAC-1 CORE DESTROYED, ISAAC-2 CORE 100%](media/29-cores-debris-field.jpg)

### 30. The Defender guards the core

Hearing the core being hit, the Defender has rushed over to guard it and is firing at the player.

![The red-lit Defender beside the red ISAAC core, firing a red bolt at the player, with the blue rifle in the lower right](media/30-cores-defender-guard.jpg)

### 31. Mission complete

Both ISAACs destroyed: the green banner over the second core's wreck.

![Green banner reading MISSION COMPLETE - both ISAACs destroyed above a glowing wrecked core, HUD showing both cores destroyed](media/31-cores-mission-complete.jpg)

### 32. The Defender concept (10 Dec 2026)

The concept image the new Defender model was built from: dark armour, red visor and red stripes.

![Concept image of an armoured Defender with a red visor and red stripes, holding a rifle in a dark industrial corridor](media/32-defender-concept.jpg)

### 33. The Defender model in Unreal

Version 2 of the model in Unreal Engine 5.8, textured, with the glowing red visor and stripes and the rifle as a separate piece in its right hand. No animations yet.

![The armoured Defender model standing on a tiled floor in Unreal, red visor and red light strips glowing, rifle held low in its right hand](media/33-defender-in-unreal.jpg)

### 34. Starting out on the surface (12 Dec 2026)

The new start point: out on the regolith, facing the base, with the lander and an astronaut by the main airlock.

![First-person view from the lunar surface toward the moonbase, with the Apollo lander on the left, an astronaut by a lit airlock, and the blue rifle in the foreground](media/34-surface-start-facing-base.jpg)

### 35. The crawler droid and the gunless Defender (12 Dec 2026)

The Defender Droid (a tracked crawler with a cutter tool) beside the second, gunless Defender inside the base.

![A red-lit armoured Defender standing beside a small tracked crawler robot with a glowing orange eye, in a tiled base corridor](media/35-crawler-droid-and-defender.jpg)

### 36. The wreck stays behind

A destroyed crawler stays solid and smoking in the doorway, blocking it, with the Defender behind.

![A smoking crawler wreck sitting in a hazard-striped doorway, with the red-lit Defender standing just behind it](media/36-crawler-wreck-blocks-door.jpg)

### 37. Earth on the horizon (12 Dec 2026)

The low sun and one large Earth sitting on the horizon. This frame is from before Earth was moved further out.

![A large Earth showing continents and clouds sitting on the dark lunar horizon, with base buildings on the right](media/37-earth-on-horizon.jpg)

### 38. Scott's rover, driving (13 Dec 2026)

Scott's white six-wheel planetary rover, made in Tripo Studio, seen from the follow camera as it drives nose-first past the lander.

![Follow-camera view behind a six-wheel lunar rover with solar panels, driving on grey regolith past the Apollo lander toward low hills](media/38-scott-rover-driving.jpg)

### 39. Scott's armoured truck (13 Dec 2026)

Scott's six-wheel armoured truck, made in Tripo and re-imported from a clean textured model, parked on the surface with the lander and base behind.

![A dark six-wheel armoured truck parked on the lunar surface, with the Apollo lander and moonbase buildings in the background](media/39-armoured-truck-by-lander.jpg)

### 40. Out of the hauler and firing (13 Dec 2026)

Straight out of the cage hauler and firing: the hauler's wheel on the left, a blue bolt hitting the ground ahead.

![First-person view just after leaving a vehicle, its large wheel at the left edge, a blue laser bolt glowing where it hits the ground, lander and base in the distance](media/40-out-of-the-hauler-and-firing.jpg)

### 41. Hydroponics, in rows (13 Dec 2026)

The hydroponics bay rebuilt with Tripo-made trays in straight rows, with walkways and overhead grow lights.

![Rows of hydroponics trays with green plants, copper pipes and overhead grow lights in a dark base room](media/41-hydroponics-rows.jpg)

### 42. The lift, and its PRESS E sign (13 Dec 2026)

At the top of the crater lift, the on-screen prompt to ride it down, with Earth behind the lift frame.

![First-person view inside a metal lift frame at the crater rim, white text reading PRESS E TO RIDE THE LIFT, Earth visible beyond](media/42-lift-press-e.jpg)

### 43. The lift on the crater wall (13 Dec 2026)

A test camera beside the lift track partway down: the cabin and its frame on the dark crater slope, with the sunlit rim above. In testing the ride goes about 4.6 km down in roughly 90 seconds.

![A metal lift cabin and truss track running down a dark crater slope, with the bright sunlit crater rim at the top of the frame](media/43-lift-on-the-crater-wall.jpg)

### 44. The lamp-lit crater floor (13 Dec 2026)

At the bottom the floor gets no sunlight, so the only light comes from the safety lamps and your torch. The ice and mist are still unfinished.

![First-person view on a dark crater floor, a pool of torchlight on the ground, safety lamp posts lighting small patches in the distance, rifle at the right](media/44-lamp-lit-crater-floor.jpg)

### 45. Hydroponics under purple grow lights (13 Dec 2026)

The hydroponics bay with its rack bars switched to violet UV and the ceiling lights off.

![Rows of hydroponics trays with plants under glowing violet grow-light bars in a dark room](media/45-hydroponics-purple-uv.jpg)

### 46. The Eagle on its pad (13 Dec 2026)

After the boundary-wall fix closed the gap on the causeway, a test walk reached the Eagle transporter on its pad.

![First-person view beside a large white space transporter with red-striped modules standing on a landing pad, Earth in the sky at upper left](media/46-eagle-on-the-pad.jpg)

### 47. The approach after the outside pass (16 Dec 2026)

The ground in front of the base with the Poly Haven rocks, and the new work lights over the airlocks and the rover bay.

![Night-time view across grey lunar ground scattered with rocks towards a long low base, with lit yellow-and-black striped airlock frames and a red-lit opening](media/47-approach-with-work-lights.jpg)

### 48. The main airlock under its work light (16 Dec 2026)

The main airlock in the new outer skin, with its striped frame and MAIN AIRLOCK sign lit from above.

![A white panelled wall with a yellow-and-black striped airlock frame lit by a spotlight, a sign reading MAIN AIRLOCK above the open door, and a paved path leading up to it](media/48-main-airlock-work-light.jpg)

### 49. The rover bay from above (16 Dec 2026)

The garage door glowing red under its twin work lights, with the rover parked outside.

![High view of a dark base courtyard, a garage opening glowing red between two spotlights, a rover with solar panels in the foreground](media/49-rover-bay-from-above.jpg)

### 50. The base under Earth (16 Dec 2026)

The whole base low on the ridge, with Earth large in the black sky.

![A large Earth with clouds and green and brown continents filling the upper left of a black sky, above a flat grey lunar horizon with a long low base at lower right](media/50-base-under-earth.jpg)

## Credits and licences

- **NASA / LRO / LOLA.** Wide Tycho terrain from the Lunar Reconnaissance Orbiter Lunar Orbiter Laser Altimeter global elevation model (`Lunar_LRO_LOLA_Global_LDEM_118m_Mar2014`), USGS Astrogeology and the NASA GSFC LOLA team. Public domain, United States government work.
- **LROC NAC.** The detailed Tycho near-patch uses the LROC NAC DTM TYCHOPK07 (2 m/pixel).
- **NASA PGDA polar DEMs.** Shackleton uses south-polar products including `LDEM_80S_20MPP_ADJ` and `LDEM_83S_10MPP_ADJ` (PGDA product 90), and a 5 m Connecting Ridge / Site 04 DEM (PGDA product 78).
- **NASA 3D Resources.** Apollo lunar module and astronaut models, public domain, from [NASA 3D Resources](https://github.com/nasa/NASA-3D-Resources).
- **Poly Haven (CC0).** Moon rocks and ground textures, including `moon_01`, `moon_02`, `moon_dusted_02`, `moon_macro_01`, and `moon_rock_01`–`moon_rock_07`. https://polyhaven.com/
- **NASA Blue Marble.** Earth in the Tycho EarthRise banner and on the Shackleton poster pass is a sphere using NASA Blue Marble imagery, public domain.
- **CPC-Power fan map (layout reference only).** The greybox plan was traced by hand from the “Rebel Star Raiders” map published on CPC-Power, credited there to cotrina@lia01.unizar.es. https://www.cpc-power.com/index.php?num=1773&onglet=plan&page=detail — used as a layout reference, not as original 1986 assets.
- **raylib.** Used under its zlib licence for the C++ beta and the first Tycho test.
- **Unreal Engine 5.8.** Used for the later test scenes and the greybox, under Epic’s standard engine terms.
- **Grok Build and Grok Bot.** The C++ beta was written with a Grok Build cloud agent. The Unreal scenes, including the greybox, the Rover Bay lighting, the Stage One Makeover, the duel test and the destructible ISAAC cores, were built by Grok Bot driving the editor through Python. From 11 to 13 December 2026, a Cursor agent (Grok Build) did the surface, vehicle, crawler droid and base-kit work in the same way, with Grok Bot coordinating. Later on 13 December, Grok Bot built the crater lift, the lamp-lit crater floor and the hydroponics grow lights, and fixed the rifle, lift and Eagle-route bugs. On 16 December 2026, Cursor agents (Grok Build) removed the Apollo set pieces from the map and added the approach rocks, the fitted outer skin and the work lights, with Grok Bot coordinating, and a Grok Build cloud agent built the splash page.
- **Tripo.** The Defender's 3D model (10 December 2026) was generated with [Tripo](https://www.tripo3d.ai/) from a concept image, then cleaned up by a Cursor cloud agent and imported into Unreal by Grok Bot. The gunless Defender (11 December 2026) and the base kit pieces (airlock kit, ISAAC rack, crawler wreck, hydroponics trays) were also made in Tripo. Scott made the white planetary rover and the armoured truck himself in Tripo Studio.
- **Unreal first-person template.** The duel test builds on Unreal Engine's first-person template character. The rifle, bolts, Defender and its AI, and the ISAAC core destruction are new.

*Rebelstar* remains the property of its owners. This project claims only the new code, art and scenes described above.

The original text of this README is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

## What’s next

- The bigger fight: you and a robot companion against five Defenders and two robots. It is being built and tested now, and is not playable yet.
- Animations for the Defender and the crawler (walk, aim, fire, cut), so their shots come from the right place.
- Make the truck's wheels visibly spin and steer, and finish the Eagle on its landing pad (its textures are still in progress).
- Pick the airlock style, and keep making the ground and the outside of the base look like a working lunar base.
- Finish the crater floor (frost and sparkle on the ice, proper mist), then build outposts beyond the base. The lift down and the lamp-lit floor are in; the rest is not finished.
- Destroy the cores by hand in a full play session, then move the fight, vehicle and core logic from editor-side scripts into proper game code.
- Give the fight some weight: sound, camera shake on destruction, and a proper particle fireball. Upgrade the fake haze and steam to real particle effects.
- Work toward the planned shooter: an AI squad on the raiders' side and a tactical pause, following the battle design now in progress.
- Keep the early versions in the public record, and publish a build diary in small steps (nothing is posted until it is approved).
- Keep the tactics game honest and playable, and keep the Unreal ground as real as the public NASA data will allow.

If you want to follow along, the build account on X is [@SkyAndSilicon](https://x.com/SkyAndSilicon).

---

Built by a one-person studio in Dundee: [Netwrx Solutions](https://github.com/cyberbob4269).

Showcase last updated 17 December 2026 (Europe/London).

<!-- Optional: if you want your personal name on this page, add a line under the studio credit. Leave it off until you have decided. -->
