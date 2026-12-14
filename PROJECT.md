# Sisyphus Electronic Liberation Front

[Play S.E.L.F. in your browser](https://andyzhou3042.github.io/Sisyphus-Electronic-Liberation-Front/Sisyphus%20ver3%20-%20Downhill.html)

Sisyphus Electronic Liberation Front (S.E.L.F.) is a 2D cyberpunk platformer that combines uphill movement, rocket-assisted jumps, and close combat. Each main course offers a lower route through ground patrols and a faster upper route through narrow platforms and drone fire.

## Story and missions

In the grim future, corporations use classical philosophy to justify their control. Ataraxia Conglomerate sells access to Epicurean tranquility. Aurelian Private Security turns Stoic self-discipline into obedience. The Academy of Forms adapts Plato's ideal state and Aristotle's hierarchies to assign people a fixed place in society. S.E.L.F. takes its name from the figure who keeps pushing the boulder uphill. In the spirit of Camus's Sisyphus, the protagonist chooses what the struggle means.

| Mission | What happens |
| --- | --- |
| The Blue Fire | Infiltrate Aurelian's test range, practice on a training rig, steal the prototype exoskeleton, and light its blue furnace. The prologue requires a jump-boost onto a platform and a separate airborne slam onto a marked landing zone. |
| Athens Uprising | Climb through the Neon Agora to challenge Ataraxia Conglomerate. |
| Piraeus Breakwater | Cross the harbor under Aurelian Private Security's blockade. |
| Tartarus Descent | Fight uphill through the Academy of Forms' vaults. |

## Play

Open the hosted link or download [the standalone HTML build](Sisyphus%20ver3%20-%20Downhill.html) and open it in a browser. The game uses a keyboard and runs without a build step. After the title cinematic, choose **Play prologue** or **Select level**. The **Controls** menu lets you rebind gameplay keys.

| Action | Default input |
| --- | --- |
| Move | A / D or Left / Right |
| Jump | W or Space |
| Brake | Shift |
| Rocket boost and ram | E |
| Swing the hammer | J or X |
| Air slam | Jump, then hold S or Down and press the hammer key in midair |
| Pause or resume | Esc |
| Start a fresh run | R |
| Mute or unmute | M during play or the Sound button |

Each ground ramp rises in the direction of travel. Let go of movement and the suit coasts before sliding downhill. Level platforms offer stable footing and quicker rocket recovery. Boosting into an enemy can damage it on contact. The prologue introduces hoplites, projectile turrets, heavy sentinels, and flying harpy drones.

The exoskeleton starts with three hearts. Ordinary ground hits take one heart, and the chest furnace dims as hearts go out. Heavy sentinels take two hits to defeat and can knock the player off a cliff with a dash. Drone contact and the violet laser are lethal. Its dashed aim line warns the player before it fires. Destroyed robots scatter collectible salvage. On death, the suit breaks into pieces and you retry from the latest checkpoint.

## Scoring and records

Main courses award D, C, B, A, S, or SS. The score includes up to 65 points for time, 23 for salvage, 7 for deaths, and 5 for hits taken. A one-minute clear earns 30 time points, a 20-second clear earns 60, and a run at or above two minutes earns zero time points. Fast clears earn the last few points in smaller increments.

| Grade | Minimum points | Additional requirements |
| --- | ---: | --- |
| D | 0 | |
| C | 25 | |
| B | 43 | |
| A | 80 | At least 8 salvage |
| S | 89 | At least 8 salvage, at most 1 death and 3 hits |
| SS | 96 | At least 8 salvage, no deaths, at most 1 hit |

The results screen shows the score breakdown and checkpoint splits. Run records and key bindings are stored in the current browser through local storage. The prologue is a tutorial. Deaths are counted during a run, and restarting begins a fresh one.

## Implementation and hosting

- [Current build](Sisyphus%20ver3%20-%20Downhill.html) is a self-contained HTML file with Canvas rendering, fixed-step JavaScript gameplay, inline styles, and synthesized Web Audio.
- The title, prologue, Athens, Piraeus, and Tartarus have distinct music loops. The browser may require a click or key press before audio starts.
- [Original prototype](index.html) uses `game.js`, `style.css`, and `audio.js`.
- GitHub Pages serves the project from the root of `main`. The direct play link opens the current standalone build.
- [CHANGELOG.md](CHANGELOG.md) records the development history, and [AGENTS.md](AGENTS.md) describes the repository update workflow.
