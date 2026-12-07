# Shackleton

<img src="media/00-earthrise-banner.jpg" alt="Unreal Engine 5.8 view across the Tycho near-patch: rocky foreground, pale crater hills, and Earth just above the rim" width="100%">

*Earth over the rim of Tycho. Unreal Engine 5.8, Tycho v8 EarthRise camera. Terrain from NASA LRO LOLA and a 2 m LROC NAC model; Earth is NASA Blue Marble (public domain). This is the top image for the showcase.*

An independent fan tactics game, named for the lunar south pole crater, inspired by [Julian Gollop](https://en.wikipedia.org/wiki/Julian_Gollop)’s *Rebelstar* (Firebird, 1986). Built in the open with [Grok Build](https://grok.com/) and Grok Bot.

This repository is a public showcase of work that is already running: a playable C++ (raylib) turn-based beta, Unreal Engine 5.8 test scenes of real lunar ground, and a first-person greybox of Moonbase Delta on Shackleton’s Connecting Ridge. It is not a store page, and it is not a finished game.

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
- Invisible guard walls ring the plinth, the pad and the walkway, because the ridge terrain mesh has no simple collision. You can walk the base, the pad and the walkway in principle; you cannot step out onto the bare crater. **Play-testing has not been done yet.**
- Some rooms follow the fan map closely (the outline, the main airlocks, mess hall, rover bay, ISAAC block, hydroponics, dormitory, and the defence-laser domes). Some uses are guesses, because the source map has no labels. A few features are not modelled yet (for example a Droid Mend module, and working security-door or laser logic).

### In progress

A public build diary, showing the early versions as well as the later ones, is being drafted. Nothing is posted until it is approved. Play-testing of the greybox is still to be done.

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
- **Grok Build and Grok Bot.** The C++ beta was written with a Grok Build cloud agent. The Unreal scenes, including the greybox, were built by Grok Bot driving the editor through Python.

*Rebelstar* remains the property of its owners. This project claims only the new code, art and scenes described above.

The original text of this README is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.

## What’s next

- Play-test the MoonbaseRidge greybox in first person. Walking the base, pad and walkway should work; stepping onto the bare crater would not, until the terrain has real collision.
- Keep the early versions in the public record, and publish a build diary in small steps (nothing is posted until it is approved).
- Keep the tactics game honest and playable, and keep the Unreal ground as real as the public NASA data will allow.

If you want to follow along, the build account on X is [@SkyAndSilicon](https://x.com/SkyAndSilicon).

---

Built by a one-person studio in Dundee: [Netwrx Solutions](https://github.com/cyberbob4269).

Showcase last updated 7 December 2026 (Europe/London).

<!-- Optional: if you want your personal name on this page, add a line under the studio credit. Leave it off until you have decided. -->
