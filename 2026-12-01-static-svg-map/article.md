---
title: Your Static Map Is Missing 3 Checks, Not Tiles
---

I spent an afternoon checking a hand-projected SVG map against the GeoJSON data behind it, and the geometry survived intact. What failed were the 3 numbers nobody inspects: the pixels the bounding box occupies, the metres-per-pixel constant under the scale bar, and the bar's own width. A tile map hides that arithmetic on someone else's server. A tile-free map is one readable file, but only if you know where its seams sit.

That is the trade the OpenStreetMap GeoJSON renderer at [Elysia Tools](https://elysiatools.com/en/tools/openstreetmap-nominatim-geojson-static-svg-map-renderer-with-styled-poi-icons-and-route-overlay) makes on your behalf. It converts a FeatureCollection into one self-contained SVG: water, greens, buildings, class-coloured roads, POI pins, a route overlay, a scale bar and the ODbL attribution embedded in the file. No tile requests, no API key, no network at render time. Each projection decision then becomes yours to defend.

## The projection is the only part you inherit for free

The renderer uses slippy Web Mercator, EPSG:3857, in its plainest form. Longitude maps as `(lon + 180) / 360`. Latitude maps as `(1 - ln(tan φ + sec φ) / π) / 2`, with the latitude clamped to ±85.05112878 — the value where the projection runs to infinity and the slippy-tile world ends.

That formula buys one property worth naming: Mercator is conformal. Locally it preserves angles, so a direction drawn on the canvas still means the same direction on the ground. Each arrow in the file depends on that.

The coordinate pass is deliberately dull. The renderer walks each geometry, collects lon/lat pairs, and builds the bbox. Two coordinates are the minimum; one is an error — which is why a FeatureCollection of pure attribute rows renders nothing at all.

## The fit is a `min()`, so one axis always gets the slack

Fitting the data to the canvas is a single line: take the smaller of the horizontal and vertical scale factors, then centre the result. Uniform scale, no stretching. Correct cartography, and a canvas that is never full.

The bundled 14-feature sample shows the arithmetic. On a default 960×640 canvas with 40 px of padding, the drawable area is 880×560. The data spans 0.0470° of longitude and 0.0240° of latitude, which projects to a bbox wider than the canvas ratio. The measured scale factor is 5,097,297 px per Mercator unit, and the map occupies 665.5×560 px.

Read that pair again: 100% of the height, 75.6% of the width. In our case that leaves 107 px of gutter on each side, because the height ran out first.

This is not a defect. It is what uniform scale costs when your data has a different aspect ratio than your canvas. It does break annotation habits: place labels against projected coordinates, never against a fraction of the canvas width, or they drift toward the middle of the picture.

## Metres per pixel comes from one latitude, and it is an approximation

A scale bar needs a ground distance for a screen distance. The renderer derives it from the equirectangular width of the bbox at the centre latitude:

`mPerPx = (Δlon × 111320 × cos(centreLat)) / (ΔmercX × scale)`

For the sample that is 4.771 m/px at 52.64°N. The 111,320 constant is metres per degree of latitude; `cos` converts a degree of longitude into the same units; the denominator is how many pixels that longitude span consumes.

Observed behaviour: this is exact at the centre latitude and drifts toward both edges, because a Mercator fit stretches vertically as latitude rises while the horizontal scale factor stays fixed. On a compact town bbox — the sample dataset is 3,175 m wide and 2,672 m tall — the drift sits below the resolution of a 9.5 pt label. Stretch the same bbox to 5° of latitude and the drift increases until the bar misreports the ground near its top edge.

That is the honest gap in the design, and it is inherent to putting one number on a conformal projection. A graticule helps: switch it on and the latitude lines show the correction visually.

## The scale bar is a lookup table aiming at 120 pixels

The bar is not computed to fit. It picks from a fixed candidate list — 100, 200, 500, 1,000, 2,000, 5,000, 10,000, 20,000 and 50,000 metres — and keeps whichever lands closest to 120 px. The bar is drawn two-tone, half dark and half white, so it reads over water and over land.

In the sample, 4.771 m/px makes 500 m the winner at 104.8 px: 12.7% short of the target, which is invisible without measuring. Push the zoom and the list shows its ends. For instance, at 0.2 m/px the smallest candidate, 100 m, renders 500 px wide — 4.2× the target, on a 960 px canvas, before any label is drawn. At 400 m/px the largest candidate, 50 km, renders 125 px.

So the bar is honest about distance and unreliable about length. The distance is a lookup; the length is whatever the list allows. For a city block it is fine. In the worst case — a single building footprint or a continental bbox — replace the bar with an explicit ratio, or measure the width after render and before you ship the caption.

## Anything linear that is not a known road class becomes a route

Here is the trap that silently reshapes your statistics. Line rendering branches three ways: a known `highway` class becomes a road, a `waterway` tag becomes a blue line, and all other linear features are treated as an overlay route — 3 px, `#2563eb`, counted.

The road table has exactly 11 entries: motorway, trunk, primary, secondary, tertiary, residential, service, footway, path, cycleway and waterway. Which means `highway: track`, `unclassified`, `motorway_link`, `primary_link`, `living_street`, `steps` and `pedestrian` all miss the table and fall through to the route branch.

The consequence is measurable. Feed the renderer a walking loop tagged `highway: footway` with two `highway: steps` connectors and the summary reports a route with extra segments: their length joins `routeKm`, and their bearings fold into the average. The sample route, a 4-segment LineString named Ridge Trail, reports 2.31 km from segments of 583.7 m, 601.4 m, 551.1 m and 578.2 m.

The fix belongs upstream: replace link classes before the render, or accept that the route figure includes them. According to the tool docs, any remaining linear feature reads as an overlay route — which clarifies the mechanism but leaves the output card reporting a distance without naming the features it counted.

## A point with no recognised tag is counted, then dropped

POI classification is a 9-entry lookup keyed on `amenity`, `tourism`, `shop` and `historic`. A restaurant or fast_food becomes an orange fork, a cafe a brown cup, a bar or pub a purple glass, a hotel or hostel a blue bed, a viewpoint a green camera, an attraction or museum or any `historic` a violet star, parking a slate P, `information` a cyan i, and any `shop` a green pin.

Anything else returns null. The point is tallied under `layers.point` and then not drawn, so it never reaches `poiCount` and never gets a label. For example, `{name: "Old Mill"}` with no tag, or an `amenity: bench`, leaves a blank where you expected a pin.

The sample reports 6 pins from 14 features, and each of the 6 carries a matching tag. When a pin goes missing, compare the feature's tags against that list of 9 before you suspect the projection.

## Bearing arrows are the one layer that cannot drift

Direction holds up. Each route segment gets a geodesic bearing from the standard formula — `atan2(sin Δλ · cos φ₂, cos φ₁ · sin φ₂ - sin φ₁ · cos φ₂ · cos Δλ)` — drawn as a rotated triangle at the segment midpoint, with the screen rotation set to bearing minus 90°. The docs call this "highlighted route LineStrings with geodesic bearing arrows", which is accurate down to the operator.

The sample's four bearings are 112.4°, 137.7°, 78.4° and 54.8°, which land on screen as 22.4°, 47.7°, -11.6° and -35.2°, averaging 95.8° across the trail. That is the number the summary card reports, and it survives any canvas size, because rotation depends on the projection's conformality and not on pixels.

Two limits matter. Arrows sit at segment midpoints, so one long segment gets one arrow and none at its ends. And the arrow follows the straight projected segment, not a great circle — fine across a town, misleading across an ocean.

## Ship the arithmetic with the picture

This is a good renderer. One SVG with embedded attribution, no tile dependency, halo labels that stay readable over water, and a policy-compliant geocoder: Nominatim is capped at 5 queries spaced 1.1 s apart, against the absolute 1-request-per-second rule, with an identifying User-Agent, and a failed query becomes a warning instead of a broken render. ODbL requires the credit, so the copyright line is embedded and linked according to the OSMF attribution guidelines.

What it cannot do is check its own output. Four gates cut that risk to a working checklist.

<ul>
<li>The fill ratio, `usedWidth / drawableWidth`, logged beside the map: 75.6% here, and a shock the first time you see it.</li>
<li>`mPerPx` recomputed independently at the centre latitude.</li>
<li>The scale bar's rendered width, measured against the 120 px target.</li>
<li>A count of linear features that missed the road table, plus points that missed the POI table.</li>
</ul>

Three of those numbers are reported in the stats panel. The bar width is the one that is not, and it is the one a reader trusts without testing.

Read the tool and its bundled example at [Elysia Tools](https://elysiatools.com/en/tools/openstreetmap-nominatim-geojson-static-svg-map-renderer-with-styled-poi-icons-and-route-overlay), and browse the wider set of map and data utilities under [the Geography category](https://elysiatools.com/en/categories/geography). Explore more tools at [elysiatools.com](https://elysiatools.com/en/tools).

Here is the part that took me a while to accept. The tile map was never the honest option; it outsources its arithmetic to a server you cannot read. The tile-free map prints its arithmetic in code you can audit — projected pixel width, metres per pixel, real bar length. The point is not whether a static map can lie. It is whether you measured the 3 numbers that would expose the lie — and can you name which one you checked last?
