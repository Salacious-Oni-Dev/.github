# Oxygen Not Included simulation SDK

*Oxygen Not Included: now with actual reasons for the oxygen to be not included.*

> [!WARNING]
> **Status: beta (`v0.1.0-beta.1`).** Interfaces can still change between releases.
> It replaces one game file, targets U60, build 764025, Spaced Out, and runs on Windows only. Keep backups of saves you care
> about, and report problems in the issues of the repository they concern.

An open replacement for Oxygen Not Included's native simulation library, a managed API that
lets mods use what it adds, and gameplay mods built on that API as working examples. Heat that
is moved instead of deleted, rooms whose air is a real mixture of gases, pipes with real
pressure, gas dissolved in liquids, and phase change that costs and releases real latent heat.

<p>
<a href="https://github.com/Salacious-Oni-Dev/oni-flagship-mods#showcase-videos"><img src="https://github.com/Salacious-Oni-Dev/oni-flagship-mods/raw/main/media/airloop.gif" width="24%" alt="A nitrogen-oxygen air loop"></a>
<a href="https://github.com/Salacious-Oni-Dev/oni-flagship-mods#showcase-videos"><img src="https://github.com/Salacious-Oni-Dev/oni-flagship-mods/raw/main/media/phaseloop.gif" width="24%" alt="A condensation cooling loop"></a>
<a href="https://github.com/Salacious-Oni-Dev/oni-flagship-mods#showcase-videos"><img src="https://github.com/Salacious-Oni-Dev/oni-flagship-mods/raw/main/media/bubblephysics.gif" width="24%" alt="Bubbles rising through water"></a>
<a href="https://github.com/Salacious-Oni-Dev/oni-sim-visualizer#showcase-videos"><img src="https://github.com/Salacious-Oni-Dev/oni-sim-visualizer/raw/main/media/simviz-interactive.gif" width="24%" alt="The simulation visualizer"></a>
</p>

**Kanim2 and Kanim Studio.** [Kanim Studio](https://github.com/Salacious-Oni-Dev/oni-livedev) ships inside the
OniLiveDev host mod for creating and editing animations and exporting buildings to their own mods.
[Kanim2](https://github.com/Salacious-Oni-Dev/oni-framework-api) represents kanims as YAML or JSON plus PNGs,
with conversion to and from game kanims that preserves their bytes on a round trip.
The framework's `OniFramework.Studio` runtime lets exported studio buildings run without the studio.

## Releases

Current: [Beta 1 (`v0.1.0-beta.1`)](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/releases/tag/v0.1.0-beta.1)

Each link opens that repository's releases, newest first:

- [oni-sim-replacement releases](https://github.com/Salacious-Oni-Dev/oni-sim-replacement/releases): the replacement `SimDLL.dll`
- [oni-framework-api releases](https://github.com/Salacious-Oni-Dev/oni-framework-api/releases): the `OniFramework.Library` and `OniFramework` mods
- [oni-flagship-mods releases](https://github.com/Salacious-Oni-Dev/oni-flagship-mods/releases): the gameplay mods
- [oni-sdk-docs releases](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/releases): the release notes, guides and preview films
- [oni-sim-visualizer releases](https://github.com/Salacious-Oni-Dev/oni-sim-visualizer/releases): the simulation visualizer
- [oni-sim-vanilla releases](https://github.com/Salacious-Oni-Dev/oni-sim-vanilla/releases): the plain vanilla-behaving `SimDLL.dll`
- [oni-dev-environment releases](https://github.com/Salacious-Oni-Dev/oni-dev-environment/releases): the development copy of the game

Browse the project online: the [Project Navigator](https://salacious-oni-dev.github.io/oni-sdk-docs/navigator/navigator.html) lists every simulation system, the machines whose recipes hide physics, and which elements exist.

[![The Project Navigator: the periodic table of which elements the game has, the substances list, and the Systems, Conversions and Graph tabs](https://raw.githubusercontent.com/Salacious-Oni-Dev/.github/main/profile/navigator-preview.png)](https://salacious-oni-dev.github.io/oni-sdk-docs/navigator/navigator.html)

## Beta 1 (current release)

Beta 1 (`v0.1.0-beta.1`) targets U60, build 764025, Spaced Out. It adds Mars and its landing
(Mod 3 Dynamic Planet), rocket barter (Mod 4 Planetary Logistics), walkable lander decks
(Mod 6 Rocket Interiors), Real Water and Backwards Physics. The framework adds chemistry,
planetary environments and logistics APIs at API level 0.3. LiveDev has its first public release
for mod authors. Each repository's `CHANGELOG.md` lists the release in full.

[Release notes](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/releases/tag/v0.1.0-beta.1) ·
[What is in Beta 1, and its known limitations](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/NEXT-ALPHA.md#beta-1)

## Where to start

- **To play the mods:** follow [Installing and removing](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/guides/installing.md).
  It says which release files to download (the `OniFramework.Library` and `OniFramework` mods and the gameplay mods), what
  they change, and how to remove them.
- **To write a mod:** start with [Getting started](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/guides/getting-started.md)
  and [Writing a mod](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/guides/mod-authors.md).
- **To see it running:** the [showcase videos](https://github.com/Salacious-Oni-Dev/oni-flagship-mods#showcase-videos)
  show each system in a test scenario.

## Repositories

| repository | what it is |
|---|---|
| [oni-sdk-docs](https://github.com/Salacious-Oni-Dev/oni-sdk-docs) | the guides: what the SDK is, how its parts fit together, installing and removing it, compatibility, and writing a mod |
| [oni-sim-replacement](https://github.com/Salacious-Oni-Dev/oni-sim-replacement) | the replacement `SimDLL.dll`, with an extension surface for mods |
| [oni-framework-api](https://github.com/Salacious-Oni-Dev/oni-framework-api) | the managed API mods call, as two mods: `OniFramework.Library`, which needs no SDK simulation library, and `OniFramework`, the simulation half; API level 0.3 |
| [oni-flagship-mods](https://github.com/Salacious-Oni-Dev/oni-flagship-mods) | Mod 1, Physical Thermodynamics + Fluid Dynamics; Mod 2, Matter / Environmental Physics; Mod 3, Dynamic Planet; Mod 4, Planetary Logistics; Mod 5, Automation / IC10; Mod 6, Rocket Interiors; Real Water; and Backwards Physics |
| [oni-sim-visualizer](https://github.com/Salacious-Oni-Dev/oni-sim-visualizer) | a standalone viewer for the simulation's state, from a recording or a running game |
| [oni-dev-environment](https://github.com/Salacious-Oni-Dev/oni-dev-environment) | a debuggable development copy of the game, with its own data and the game's debug tools working again; profiler support for build 764025, intro audio cleanup and LiveDev setup |
| [oni-livedev](https://github.com/Salacious-Oni-Dev/oni-livedev) | hot reload for mod code: edit, save, and the change runs in the open game; first public release |
| [oni-sim-vanilla](https://github.com/Salacious-Oni-Dev/oni-sim-vanilla) | a plain `SimDLL.dll` that behaves like the game's own, with no extensions and every part documented; frozen, and not used by the SDK; unchanged, with comparison target build 744825 |

Mods built on the SDK need one of two framework mods, both in the
[oni-framework-api](https://github.com/Salacious-Oni-Dev/oni-framework-api) release: a mod that uses
the replacement simulation library needs `OniFramework` together with `OniFramework.Library`, which
it is built on; a mod that does not needs only `OniFramework.Library` 1.3 or later, and runs on the
game's own `SimDLL.dll`.

Mods that stand on their own, including a frame-rate and load-time mod and a garbage-collector
runtime with shorter freezes, are in [Salacious-Oni-Mods](https://github.com/Salacious-Oni-Mods).

## Replacing a game file

The SDK replaces one file of the game, `SimDLL.dll`. That is a lot to ask, so:

- the full source of the replacement is in [oni-sim-replacement](https://github.com/Salacious-Oni-Dev/oni-sim-replacement),
  and you can build it yourself;
- every release publishes the file's SHA-256, and the framework checks it and the game build
  before putting the file in place;
- the game's own file is kept, and put back when you remove the SDK.

The [installing guide](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/guides/installing.md)
covers exactly what is replaced and how to get back to the unmodified game.

## What comes next

Releases follow a regular cadence, currently a trial of about ten days between releases.
[What comes next](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/NEXT-ALPHA.md) has
the detail.

Bug reports and ideas are welcome in the issues of the repository they concern.

---

Oxygen Not Included is developed and published by Klei Entertainment. This project is not
affiliated with or endorsed by Klei.
How this project follows Klei's modding guidelines, rule by rule: [COMPLIANCE](https://github.com/Salacious-Oni-Dev/oni-sdk-docs/blob/main/COMPLIANCE.md).

Development of this project uses AI coding assistants. All changes are reviewed, tested and
released by the maintainer.
