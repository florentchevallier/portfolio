---
title: The Square Squire
kind: Browser tool
status: Live online
year: 2026
order: 4
featured: true
summary: >-
  Where should I ride next to grow my Squadrats yard? A browser tool that reads your tiles, finds the cheapest
  bridges to your clusters, spots the tiles no public way reaches, and turns a selection into a GPX frame.
lead: >-
  Squadrats turns the map into a grid of tiles you collect by riding or walking through them. The Square Squire
  answers the question every player ends up asking: which tiles are worth the detour? Everything runs in the browser,
  and no file ever leaves your computer.
tags: [JavaScript, Leaflet, OpenStreetMap, Wandrer, Graph algorithms, IndexedDB]
cover: cover.jpg
cover_alt: "Squadrats tiles over a topographic map: a planned ride in pink, its new tiles in yellow, the yard it gains hatched in green, two clusters it connects in red"
cover_ratio: 1800 / 600
icon: icon-rail.webp
icon_alt: "The Square Squire icon: a bike riding across green map tiles towards a flag"
links:
  - {label: Open the tool, url: "https://florentchevallier.github.io/square-squire/", primary: true, card: true}
  - {label: Source code, url: "https://github.com/florentchevallier/square-squire"}
facts:
  - {label: Role, value: "Concept, algorithms design, testing on my own data. Code written with an AI assistant."}
  - {label: Status, value: "Live on GitHub Pages; ride export in beta"}
  - {label: Input, value: "Squadrats export (KML), GPX routes, Wandrer exports (KMZ)"}
  - {label: Privacy, value: "Everything computed in the browser; only file names are remembered"}
  - {label: Built with, value: "Leaflet, canvas tile layers, JSZip, IndexedDB"}
  - {label: Format, value: "One HTML file of about 1,200 lines, no build step, no backend"}
  - {label: License, value: "MIT"}
---

## The game behind it

[Squadrats](https://squadrats.com/) divides the world into the tiles of web maps: *squadrats* at zoom 14 (about 1.6 km
on a side in Munich) and *squadratinhos* at zoom 17. A tile counts once a GPS track goes through it. The scores that
matter are the **yard**, the largest connected block of tiles whose four neighbours are all visited, and the
**Übersquadrat**, the largest square of visited tiles.

After a few thousand tiles, choosing the next ride stops being obvious. The yard is surrounded by holes, there are
islands of complete tiles (clusters) all around, and one well-placed tile can merge a cluster worth dozens of tiles
into the yard, while another adds exactly one. The Square Squire makes those differences visible.

## Find the easiest gains

Drop the Squadrats export and the map shows visited tiles, yard, clusters and Übersquadrat; the computed sizes are
checked against the ones in the export. Then the tool looks for **bridges**: the cheapest set of tiles that connects
each cluster to the yard, with the exact number of tiles it would add.

<figure>
  <img src="bridges.jpg" alt="The Square Squire with its side panel, the yard in green, clusters in orange and bridges in purple labelled with their gain" loading="lazy">
  <figcaption>Bridges in purple, labelled with their gain: here, the bridge to a cluster of 13 complete tiles adds 37 to the yard.</figcaption>
</figure>

A bridge is a shortest path on the tile grid, computed with Dijkstra's algorithm. The cost of a tile is not its distance
but the number of unvisited tiles that must be ridden for it to become complete: itself and the missing neighbours of its
cross. The gain is then recomputed exactly with a union–find on the grid, because merging a cluster can also complete tiles
in between.

## Plan, then check

Tiles can be clicked to plan them, and a GPX route can be dropped to see what it would bring. The stats box compares the
current state with the selection: new tiles, yard, Übersquadrat, and which clusters get connected.

<figure>
  <img src="planned.jpg" alt="Planned tiles in turquoise, the yard they would gain hatched in green and two connected clusters in red, with the stats box showing the yard growing from 1,034 to 1,084" loading="lazy">
  <figcaption>Eighteen planned tiles: two clusters join the yard, which grows by 50 tiles.</figcaption>
</figure>

The planned tiles are exported as a GPX, in visiting order (nearest neighbour, then 2-opt). In each tile the waypoint sits
just inside the edge, where the detour between the previous and next tile is the smallest: a tile counts as soon as you
enter it. This GPX is a frame, not a route: it goes into a real route planner such as Komoot, where the ride is adapted to the
roads.

<figure>
  <img src="gpx-result.jpg" alt="The resulting 41.5 km ride in pink over the planned area, its new tiles in yellow and the yard gained hatched in green" loading="lazy">
  <figcaption>The ride built from that frame: 41.5 km, 17 new tiles, yard +50.</figcaption>
</figure>

## Tiles you cannot reach

Some tiles are not worth planning at all: a military site, a private estate, a lake. [Wandrer](https://wandrer.earth/)
exports list the publicly accessible OpenStreetMap ways, one file for bikes and one for walkers. From them the tool marks a tile
**impossible** when no way enters it, **uncertain** when a way only cuts a corner or runs along its edge, and finds tiles
reachable **on foot only** or **by bike only**. Bridges avoid impossible tiles and count uncertain ones as three.

Getting this right took more geometry than expected. Sampling points along a way missed corners, so each segment is walked
exactly through the tiles it crosses. Wandrer exports are clipped to an area, so a tile near the edge of a file would look empty;
the coverage is therefore deduced from the ways themselves, by blocks of tiles, and only tiles well inside it are judged.

## Decisions worth explaining

- **No server.** The files describe where people live and ride. Keeping every computation in the browser removes the question
  of what happens to them. Only file names (and, on Chrome and Edge, a handle to reopen them) are stored, in IndexedDB.
- **Canvas tiles instead of vector layers.** Tens of thousands of tiles and Wandrer lines would choke an SVG layer. Each layer is
  a Leaflet grid of canvases fed by a spatial index, and lines smaller than a pixel are skipped at low zoom.
- **Hatching for the yard gained.** It is drawn above the new tiles and the connected clusters, so all three stay readable at once.

## What I learned

**Check against the ground truth.** Comparing every computed size with the numbers in the export caught bugs that looked
plausible on the map, such as a union–find label that was never counted.

**Local knowledge makes the best test data.** The rules for uncertain tiles came from places I know: a fenced site whose
only path follows the fence, a river path that only grazes a corner.

**How I worked.** I built this with an AI coding assistant. I defined the rules of each feature, checked every result on my
own tiles and rides, and decided what stayed. The assistant did most of the typing.

## What comes next

- Feedback from other players, starting with the [r/tilehunting](https://www.reddit.com/r/tilehunting/) community, and tests far
  from Munich: west of Greenwich and south of the equator.
- Compare exporting waypoints and a route, to see which imports better into route planners.

## Data and credits

Basemaps by [Esri](https://www.esri.com/), [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors and
[CyclOSM](https://www.cyclosm.org/). Map library: [Leaflet](https://leafletjs.com/). Tile data from the player's own
[Squadrats](https://squadrats.com/) and [Wandrer](https://wandrer.earth/) exports.
