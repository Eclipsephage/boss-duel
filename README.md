# Dusk Warden

A single-player 3D boss duel for the browser, built with [ORC BLOOD](https://github.com/TheOrcDev/orc-blood).

![The knight faces the basalt golem in a ruined sandstone arena at sunset](docs/screenshot.png)

You play a cobalt knight fighting a towering basalt golem in a circular ruined arena under an amber sunset. Read the glowing danger rings, roll clear of each blow, and strike while the golem recovers.

## How to play

The title screen has Begin, How to Play, and Settings. Settings lists either the keyboard or the gamepad. Both devices stay live.

| Keyboard | Gamepad | Action |
| --- | --- | --- |
| Enter | Start | Begin, and choose a menu row |
| W A S D | Left stick or D-pad | Move |
| Mouse | Right stick | Orbit the camera |
| Space | A | Dodge-roll (30 stamina) |
| Left click | X | Light strike (1 damage) |
| Right click | Y | Heavy strike (3 damage, 45 stamina) |
| R | Pause menu, Restart | Restart |
| Esc or P | Start | Open the pause menu |
| Esc | B | Back on a menu, and resume from pause |
| M | | Mute or unmute |

In the pause menu, W and S move the highlight, Enter chooses, and Esc goes back or resumes. While the mouse is captured, the browser uses the first Esc to release it, so press Esc again or use P.

The first click in the game window captures the mouse.

- Every golem attack is announced by a red danger ring that lasts 0.7 seconds. Roll out of it or through it.
- The golem can only be hurt during its recovery, when its runes turn blue. At other times your blade glances off.
- Strike from behind during recovery to hit the crystal on the golem's back for double damage.
- Stamina refills after a short pause. The bar flashes when you don't have enough for a roll or heavy strike.
- At half health the golem enters its second phase and chains two attacks together. It also sends out a low shockwave ring that crosses the whole court, so roll through it as it reaches you.
- Win by draining the golem's health bar. You lose when all four health pips are gone.

## Running it

You need Linux on x86-64, a Mac with Apple silicon, or Windows 10 or 11 on x86-64, plus Node 22 or newer, Git, and a browser with WebGPU such as a current Chrome or Edge.

Clone this fork of ORC BLOOD next to the game and install its tools once. Publishing copies the page files from that checkout, including gamepad support:

```sh
git clone https://github.com/Eclipsephage/orc-blood ../orc-blood
node ../orc-blood/cli/orc.mjs doctor --install
```

Then start the game from this folder:

```sh
node ../orc-blood/cli/orc.mjs open .
```

## Publishing

The live game is [https://dusk-warden-six.vercel.app](https://dusk-warden-six.vercel.app). Vercel serves the `publish/` folder from this repository. It does not compile the game.

Build that folder from this directory:

```sh
node ../orc-blood/cli/orc.mjs publish
```

`orc publish` checks the game and writes the files a browser loads, including `pad.js` from the fork. Commit `publish/` together with the game change and push `main`. A push that leaves `publish/` unchanged leaves the live game unchanged.

Vercel is set to Framework Preset Other, an empty Build Command, and Output Directory `publish`.

## Development

The commands below use `orc` as shorthand for `node ../orc-blood/cli/orc.mjs`.

```sh
orc check          # types, build, shaders, sounds and the recorded plays
orc play win       # replay a script from plays/
orc see win        # render a picture into .orc/see/
```

The game runs in fixed 1/60-second steps, and the golem follows a fixed attack pattern, so the same inputs always give the same fight.

| Path | Contents |
| --- | --- |
| `game/game.blood` | Game state and the main loop |
| `game/tuning.blood` | Health, speeds, ranges and timings |
| `game/knight.blood`, `game/golem.blood` | Fighter rules |
| `game/pilot.blood` | The built-in player that records the winning play |
| `game/sculpt.blood`, `game/*_meshes.blood` | Procedurally sculpted triangle meshes |
| `game/scene.blood`, `game/*_rig.blood`, `game/effects.blood` | Lighting, posing and effects |
| `game/stage.blood` | Camera and animation state |
| `game/words.blood`, `game/sounds.blood` | Screens, HUD and audio |
| `plays/` | Recorded win, lose, restart, pause and menu scripts |
| `publish/` | The built game that Vercel serves |
| `engine/` | The vendored ORC BLOOD engine |

`AGENTS.md` has the rules for working on this project with a coding agent.

## Credits

See [CREDITS.md](CREDITS.md). The engine in `engine/` is available under the MIT or Apache 2.0 license.
