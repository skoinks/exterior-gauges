# Gauges Overhaul

![Gauges Overhaul](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

Shows your truck's own speedometer and rev counter on the screen while you drive in the outside view. Your game files are not changed.
It was called Exterior Gauges before version 1.2.

![Speedometers and rev counters of many trucks, with moving needles](images/dials.gif)

- All 120 trucks in the game have the dials from their own cab, with moving needles. If a truck has no speedometer or rev counter, it gets one
  from a similar truck.
- Many speedometers in the game are wrong. These show the real speed.
- The gauges stand in the order of the truck's real dash. The gear is shown between the dials.
- Trucks from other mods show their own dials if they can be read. If not, they borrow another truck's: a
  scout gets the Khan 317 Sentinel's, a scout with a tank of 120 liters or more the TUZ 420's, and any other truck the Kenworth 963's.
- The warning lamps and the distance and hour counters on the dash work, in the cab too. 108 of the 120 trucks have some.
- A truck without a distance counter gets one under the gear. Some heavy machines get an hour counter. Each truck keeps its own distance and hours.
- The speedometer needle in the cab shows the right speed too, on 75 of the game's trucks that have it wrong. Air and oil gauges in the cab
  that never moved work on six trucks, and the clocks of five show the game's time of day.
- The dials light up with the headlights, in the cab and in the outside view.
- The dials are hidden in the cab, in menus and while you use a crane.

![The dials in the outside view light up with the headlights](images/lit_outside.gif)

![The same in the cab](images/lit_cab.gif)

The TUZ 108 Warthog starts: battery, handbrake, glow plug, headlights, then the diff lock.

![A dash with working warning lamps in the outside view](images/lamps_outside.gif)

The same in the cab, here in the Don 71.

![The Don 71's dash in the cab with working warning lamps](images/lamps_cab.gif)

![Driving a Pacific P16 with its dials on the screen](images/driving.gif)

Trucks with a whole instrument cluster show all of it.

![Instrument clusters of thirteen trucks, with moving needles](images/clusters.gif)

| | |
|---|---|
| ![Khan Lo4F](images/khan_lo4f.jpg) | ![Chevrolet CK1500](images/ck1500.jpg) |
| ![International Fleetstar F2070A](images/fleetstar.jpg) | ![Ford F750](images/f750.jpg) |

## With other mods

- **Next Gen Gameplay:** switch on **Next Gen gauges** in MODS. It adds gauges for fuel, brake air, water temperature, oil temperature and boost, also from
  the truck's own cab where it has them. You can hide that mod's own gauges in its F2 menu.
  The gauges on the screen go with the game's speed panel, so a HUD setting that hides the panel, such as immersive mode, hides them too.
  That mod's own gauges stay on. Scouts only get a brake air gauge if there is one
  in their cab.
- **[Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul):** the rev counter and the gear follow its gearbox. Use version 1.20 or newer.

| The two main dials, gear indicator off | With Next Gen Gameplay and Next Gen gauges on |
|---|---|
| ![Kenworth 963 with a speedometer and a rev counter](images/kenworth_basic.jpg) | ![The same truck with fuel, brake air, water temperature and boost gauges and the gear](images/kenworth_all.jpg) |

## Settings

They are under **MODS**, in the main menu or the in-game Settings.

| Setting | Default | What it does |
|---|---|---|
| Gauges in outside view | On | Shows the gauges on the screen in the outside view. Off, the lamps and dials in the cab still work |
| Gauges Overhaul size | 100% | How big the dials are, up to 200% |
| Gear indicator | On | Shows the gear between the gauges |
| Next Gen gauges | Off | Adds the other gauges. On only with Next Gen Gameplay |
| Only its own gauges | Off | Shows only the gauges the truck has in its own cab, and nothing from other trucks |
| Dash lamps and counters | On | Makes the warning lamps and counters on the dash work, in the cab and outside. |
| Lit gauges in outside view | On | The gauges in the outside view light up with the headlights |
| Distance counter | On | Shows a distance or hour counter under the gear for a truck without its own |
| Cab gauge fix | On | In the cab, the dials light up with the headlights, speedometers show the right speed, air and oil gauges that never moved work, and clocks show the game's time. Takes a restart to change. If you also have Overdue Maintenance, its own Speedometer fix is grayed out while this is on |
| Gauges Overhaul X | 50 | How far across the screen: 0 is the left edge, 100 the right |
| Gauges Overhaul Y | 92 | How far down the screen: 0 is the top, 100 the bottom |

## Requirements

- SnowRunner on PC, Steam or Epic. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game.

**The first start:** the mod makes the pictures of the dials from your own game files, about 40 MB. It does this in the background and can take
some minutes. You can play meanwhile, and a line at the bottom of the screen says so if your truck's dials aren't ready. It happens again only
after a game update or a new version of the mod. New truck mods are added at the next start.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

To uninstall, delete `scripts\srmods\exterior_gauges.srmod`, `scripts\sr_dials.asi` and the folder
`Documents\My Games\SnowRunner\Media\Mods\sr_dash`. The distances are in `Documents\My Games\SnowRunner\sr_odometer_*.txt`. If you have no other Sideloader mods, delete `scripts\srloader.asi` too.

## Known limits

- Modded trucks aren't guaranteed to work. That includes mods that change the game's own trucks, even if it's only a bumper. A truck whose
  gauges can't be read borrows another truck's.
- The speedometer of a truck from another mod is as right or wrong as the one in its cab.
- Volts, amps and oil pressure have no gauges of their own, because the game has no real values for them.
- The game doesn't keep each truck's distance, so the total starts at 0 and counts from when you install the mod. The trip counter starts at 0 each
  time you start the game.
- If there are several trucks of the same model on the map, the cabs of all of them show your truck's lamps and counters.
- Lamps for things the game doesn't have, such as turn signals and ABS, stay dark. Lamps without a sign stay as the game has them.
- Co-op is untested.

## Languages

The mod follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **No dials, or some are missing:** check that `sr_dials.asi` is in `Sources\Bin\scripts` too. If it is, `sr_dials.log` says what went wrong.

Report problems in Issues and attach `srloader.log` and `sr_dials.log` from `Documents\My Games\SnowRunner`.

## My other mods

- [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul): real gear shifters
- [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance): QoL and bugfix pack for SnowRunner
- [Weather and Effects Overhaul](https://github.com/skoinks/weather-effects-overhaul): weather, wipers, smoke, mud and headlights
- [Immersive Minimap and GPS](https://github.com/skoinks/immersive-minimap-and-gps): a minimap in the corner and a GPS on the dash
- [Paint Shop Overhaul](https://github.com/skoinks/paint-shop-overhaul): paint for addons, rims and trailers
- [Seat and Mirror Adjustment](https://github.com/skoinks/seat-and-mirror-adjustment): move the driver's seat and turn the mirrors
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Credits

- [joeyduquebec](https://mod.io/g/snowrunner/u/joeyduquebec): tested the gauges of every truck in the game

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.
