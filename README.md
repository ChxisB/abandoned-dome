# Abandoned Dome

A war-torn observatory under artillery at dusk.

![Abandoned Dome](.github/picture.jpg)

A demo project for the Orblit engine. It needs Orblit 2.9.0 or later. Open this
folder in Orblit and press Play. It starts with a camera flight.

| Key | Does |
| --- | --- |
| Tab | Switches between the flight and walking |
| W A S D | Walk |
| Shift, Space, C | Run, jump, crouch |
| Esc | While walking, goes back to the flight. Otherwise quits |

## The editor and Play

The editor shows the whole building, what is in it and what stands round it. It
does not show the land, the trees, or the grass and stones on the ground. Graphs
make those as the scene starts. Press Play to see them.

Play opens on an artillery strike that brings down the south side. A move key,
Space or Tab skips it, and the damage is done at once. Then a camera tours the
site until you take over.

## Main nodes

| Node | What it does |
| --- | --- |
| Sky | The time of day, cloud and haze |
| Wind | Its speed and gusts move the trees and smoke |
| Art, Floors, Roofs, Dressing | The building and what is in it |
| Solid, Bounds, Lip590, Lip596 | What you bump into, including unseen walls |
| Shelled | A Destructible3D. The side the shells break |
| SouthFace | What hangs on those walls. The first hit hides it |
| Catch | A floor under the ground that stops falling debris |
| Ground, Land | The land. Land's `land` metadata holds the seed |
| Trees, Dress | The trees, and the graph that grows them and lays debris |
| Lamps, Blazes | Failing lamps and fires |
| Horizon | Gun flashes far off |
| Strike | The shells, their bursts and the camera that watches |
| Tour | The camera tour |
| Player | The walker |
| Film | Six fixed views in its Shots |
| Grain | Film grain and dark corners |

## The graphs

A graph is a `.ograph` file. Open it from the FileSystem dock. On Play they
start in this order.

1. `land.ograph` on Land raises the hills and levels the site.
2. `dome_dress.ograph` on Dress grows the trees and lays stones and debris.
3. `dome_flicker.ograph` on Lamps and the fires makes the light waver.
4. `dome_flashes.ograph` on Horizon flashes the sky now and then.
5. `dome_strike.ograph` on Strike waits a second, then fires the shells. It
   breaks Shelled, throws dust and fire, and rests the rubble.
6. `dome_tour.ograph` on Tour flies the camera when the strike ends. It also
   sets how the walker moves and what it bumps into.
7. `film.ograph` on Film lifts the walker and the shots onto the land. Tab and
   Esc move between flight and walking.

## What to change first

- **Seed.** Select Land, open Metadata, then `land`, and change `seed`. You get
  new hills round the site. The building stays as it is.
- **Weather.** Select Sky and change `time_of_day`, `cloud_coverage` or `haze`.
- **Wind.** Select Wind and change `speed` or `gustiness`.
- **Camera tour.** Select Tour and open its `moves` metadata. Each row holds the
  points the camera passes, the points it looks at, the field of view and the
  seconds it takes.
- **Where walking starts.** Move Player.

## Use it as a base

- **Start walking.** Open `film.ograph`. The last step of `_start` calls `walk`
  with `false`. Set it to `true`. The building starts already damaged.
- **Drop the tour.** Select Tour and set Run, Mode to Disabled. The flight then
  uses the views in Film/Shots. Do not delete Tour, because its graph also sets
  up the walker.
- **Keep only the land.** Delete every top node except Sky, Wind, Ground, Land,
  Player, Film and Grain. The hills and the flat site stay.

## Known limits

- The building has a fixed layout. A new seed changes only the land round it.
- Environment has no film grain or dark corners. A canvas shader draws them.
- SkyCycle overwrites the Environment's exposure, depth fog and ambient light.
- A ground slot does not notice a noise texture that arrives late. The land
  graph sets the slots again. Without that the ground can stay grey.
- The engine reports a sound still playing at quit as a leak. The graphs stop
  their sounds first.
- The editor warns that DeviceSampler reads no input. Walking still works.

## What of Orblit it shows

| Feature | Here |
| --- | --- |
| `WorldGenerator` | Land from a seed |
| `Ground3D` | The overgrown yards and the hills, and what is set on them |
| `GroundPalette` | Dead meadow, cracked roads, shell holed earth and rock on the slopes |
| `GroundBrush` | Levels the map and paints its roads |
| `GroundGrass` | Dry grass over the yards |
| `GroundProp` | Far trees by Ground3D.scatter, and placed tufts, leaves, stones and debris |
| `TreeMesh3D` | Poplars, birches and shrubs, grown as the level loads |
| `SkyCycle` | Dusk under a heavy sky, and the haze over the grounds |
| `SkyCycle.clouds_enabled` | Low, heavy cloud with shape, seen through the broken dome |
| `Wind3D` | Sways the branches and moves the grass, leaves and cloud |
| `CSGPolygon3D` | The floors, the walkway and the landings |
| `CSGCombiner3D` | Roofs with holes cut in them |
| `OccluderInstance3D` | Thick walls hide what is behind them |
| `ReflectionProbe` | Indoor light and reflections |
| `FogVolume` | Thick air indoors |
| `Environment.volumetric_fog_enabled` | Haze lit by the lamps and fires |
| `Environment.ssao_enabled` | Ambient occlusion |
| `Environment.glow_enabled` | Glow |
| `Environment.adjustment_enabled` | Colour correction |
| `CPUParticles3D` | Smoke columns, fires, falling ash and leaves, and dust |
| `Decal` | Shell holes, soot, scorch marks, bullet holes, puddles and a wall map |
| `Shader` | Film grain and darkened corners, which the engine does not have built in |
| `Label3D` | Lettering on the walls |
| `Curve3D` | The path of each move of the camera flight |
| `OmniLight3D` | Failing lamps, the glow of the fires and gun flashes far off |
| `AudioStreamPlayer` | Wind, far-off shells and footsteps |
| `Destructible3D` | The south side of the building, which the strike breaks into blocks, slabs and plates |
| `CharacterBody3D` | The walker, when you take over |
| `FirstPersonController3D` | Your own walking, with head bob and footfalls |
| `DeviceSampler` | Keys and mouse |
| `CameraDirector3D` | Holds the flight, the strike's camera, the walker's eye and the still views |
| `VirtualCamera3D` | Those cameras |

Licence: see `LICENSE.md`.
