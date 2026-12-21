# SimHub Dashboard: Trucker Information

A 960x540 SimHub dashboard for Euro Truck Simulator 2 and American Truck Simulator: speed, speed limit, cruise
control, RPM, fuel, temperatures, air pressure, warning lights, job and rest-stop info. It has a driving screen and
an idle screen.

## Requirements

- SimHub 9.x with ETS2/ATS telemetry
- The [DevDogs Truck Simulator](https://github.com/DevilDogTG/SimHub.Plugins.TruckSimulator) SimHub plugin (`DDTruckPlugin.*` properties)

Values follow the game's Regional settings (length, weight, temperature, volume, fuel consumption, pressure and
currency) through the plugin's `Units.*` properties, 1.5.0 or newer. With an older plugin the dashboard shows metric
units and the game's native currency.

The gear is named the way the truck's own dashboard names it: crawler gears `C` (one) or `C1` `C2` (two), then
`1`, `2`...; `OD` on Scania's Opticruise overdrive gearbox; `R` or `R1`, `R2`... for reverse. The game keeps these
names in each gearbox's data, not in telemetry, so the dashboard recognises the gearboxes that have crawler gears by
their gear count and first ratio (every gearbox in ETS2 and ATS 1.62). A name set in SimHub's ETS2/ATS game settings
(Gear names, SimHub 9.13.12 or newer) takes precedence, for a modded gearbox for example.

The air pressure gauge runs from the truck's emergency brake level (empty: the brakes lock) to its full tank. The game
does not report how much the tank holds, so the DevDogs plugin learns it for each truck model and keeps it after
SimHub restarts (`Air.TankMax`, plugin 1.18.0 or newer); it also hides the gauge for a vehicle with no air system (the
ATS Road Trip cars). With an older plugin the gauge starts at the game's own tank (ETS2 10 bar, ATS 8.5 bar) and grows
to the highest pressure seen while SimHub runs.

## Install

1. Download `Trucker.Information.vX.Y.Z.simhubdash` from the newest `truckerinformation-v*` release in the
   [packages repo](https://github.com/DevilDogTG/Packages.DevDogs.TruckSimulator/tree/main/products/truckerinformation)
   (or from this repository's releases page).
2. Double-click it, or import it in SimHub's Dash Studio.

From DevDogs Truck Simulator 1.14.0, the plugin's Settings tab can install the dashboard and its later updates
for you.

## Layout

| Path | What it is |
|---|---|
| `src/Trucker Information/` | The dashboard folder exactly as SimHub stores it in `DashTemplates` |

`.simhubdash` exports are not tracked; they are attached to GitHub releases here and in the packages repo.

## Editing

Edit the files in `src/Trucker Information/` with a script, not in Dash Studio:

- `Trucker Information.djson` is one minified JSON line. Replace exact strings, check that the file still parses,
  and never pretty-print it back.
- The title, description and `DashboardVersion` are stored twice: in the `.djson` and in
  `Trucker Information.djson.metadata`. Change both together.

Dash Studio saves into SimHub's own `DashTemplates\Trucker Information\`, not into this repo. The plugin's next
install or update replaces that folder and keeps the old copy as `Trucker Information_<date>_<time>.zip` beside it.

## Trying a change in SimHub

SimHub gets the dashboard the way players do: from DevDogs Truck Simulator's Settings tab (1.14.0 and newer), which
installs it from the packages repo's channel.

- A finished change ships as a stable release (see [Releasing](#releasing)). A problem found in game afterwards is
  fixed in the next patch version.
- Unfinished work that needs a real test in game goes out as a beta, `X.Y.Z-dev.N`, on the beta channel (see the end
  of [Releasing](#releasing)). To get it, set the plugin's **Update channel** to **Pre-release** and install the
  update from its Settings tab.

## Readable diffs

`Trucker Information.djson` is a single minified JSON line. Register the pretty-print diff driver once per clone:

```powershell
git config diff.djson.textconv "PYTHONUTF8=1 python -m json.tool --no-ensure-ascii"
```

## Releasing

Every PR that bumps `DashboardVersion` is released once it merges. PRs without a bump are not released.

`DashboardVersion` (set in Dash Studio's dashboard properties) is `X.Y.Z`, bumped in the PR that makes the change:

| Bump | When |
|---|---|
| X | A deliberate major release, decided by the maintainer |
| Y (Z resets to 0) | A new feature, or a dependency update: SimHub, the DevDogs plugin, or another plugin |
| Z | A fix to something that already exists |
| None | Hidden layers, refactors with no visible change, repo tooling |

A `.simhubdash` is a zip of the `Trucker Information/` folder, so build it from the merged commit rather than exporting it
from Dash Studio. It then holds exactly the files tracked under `src/` (SimHub's `_Backups/` is git-ignored):

```powershell
git archive --format=zip -9 -o "Trucker.Information.v<version>.simhubdash" <commit>:src
```

Tag that commit and publish the release with the file attached:

```powershell
git tag -a v<version> <commit> -m "release: v<version>"
git push origin v<version>
gh release create v<version> --title "v<version>" --notes-file <notes.md> --verify-tag "Trucker.Information.v<version>.simhubdash"
```

The release notes state the SimHub version the dashboard was saved with and the minimum DevDogs Truck Simulator plugin version.

### Packages repo

Every release is also published, with the **same file**, to the family's
[packages repo](https://github.com/DevilDogTG/Packages.DevDogs.TruckSimulator) as `truckerinformation-v<version>`.
Upload the file you attached above rather than a new build: `git archive` of a tree stamps the entries with the
current time, so a rebuild has a different SHA-256. Follow the packages repo's
[CHANNELS.md](https://github.com/DevilDogTG/Packages.DevDogs.TruckSimulator/blob/main/CHANNELS.md) order: release
first, check the download, and only then the channel file.

```powershell
gh release create truckerinformation-v<version> "Trucker.Information.v<version>.simhubdash" -R DevilDogTG/Packages.DevDogs.TruckSimulator --target main --title "Trucker Information <version>" --notes-file <public-notes.md>
gh release download truckerinformation-v<version> -R DevilDogTG/Packages.DevDogs.TruckSimulator -D <empty folder>
```

The downloaded file's SHA-256 and size must equal the local file's. Then, in a checkout of the packages repo, set
`stable` in `products/truckerinformation/channel.json` (`version`, `tag`, `url`, `sha256`, `size`, `notes`,
`published`) and push it to `main` as `truckerinformation <version> on the stable channel`. The public notes leave out
`#N` PR references, which would link the packages repo's own issues there.

DevDogs Truck Simulator (1.14.0 and newer) installs and updates the dashboard from that channel file. It extracts the
package into `DashTemplates\Trucker Information\` and compares the installed `DashboardVersion` with the channel's
version, so it refuses a package that does not keep this shape:

- every entry under the one top folder `Trucker Information/` (no other root, no rooted or `..` path), including
  `Trucker Information.djson` and `Trucker Information.djson.metadata`;
- `DashboardVersion` in both files equal to the release version exactly;
- at most 20 MB.

A beta for testers is `X.Y.Z-dev.N`: set `DashboardVersion` to it on the pushed feature branch, build from that commit,
tag `vX.Y.Z-dev.N`, publish both releases with `--prerelease` (titled `vX.Y.Z-dev.N` and
`Trucker Information X.Y.Z-dev.N`) and set `beta` instead of `stable` in `channel.json`. Set `DashboardVersion` back
to `X.Y.Z` before the PR merges. Tags are never moved or reused.
