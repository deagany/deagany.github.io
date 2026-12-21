# Changelog

## 0.02 — 2026-12-20

A redesign around one idea: show snow conditions within seconds. Built as a fork; 0.01 is untouched.

### Added
- Signature snow scene (`js/scene.js`): an oversized conifer fixed to the ground, a 180 cm snowboarder holding
  a board, and a penguin, all standing on the snow surface. Drawn as vector shapes in world centimetres.
- 2D camera: pans up as snow deepens, zooms out only when needed, and can reveal the tree top or a buried tree.
- Depth ruler on the scene in cm/m or in/ft, with a label on the snow surface and a dashed "now" marker.
  The ruler, snow and characters share one transform, so camera moves cannot change a measurement.
- Snow layers: fixed earth, current snowpack (dashed reference), snowpack at the selected time, and new snow
  drawn brighter on top. Depth comes from the weather model; new snowfall is reported separately, with any
  difference labelled as settling or melt.
- Weather-reactive rider: storm, cold, warm and wet outfits, raised or lowered goggles, face covering,
  braced posture in strong gusts, celebration in exceptional powder.
- Penguin behaviour: walks around and usually settles to the right of the rider; blinks, glances, hops,
  sits at night, looks up in snowfall, wears a scarf below -10 °C.
- Weather background: sun, moon and stars, clouds, snowfall and rain particles, wind, fog.
- Snow look by estimated quality: powder, heavy or wet, ice with highlights, slush with puddles.
- Forecast chart: model snow depth as a line with hourly snow and rain bars, scrubbable, with NOW, 24H, 3D,
  7D and 14D ranges, playback, and a dotted line beyond five days.
- Light and dark appearance (auto, light, dark) and a Settings sheet.
- Light haptic ticks where the browser supports vibration.
- Discovery lists: best powder today, biggest upcoming storms, most snow this week, best nearby,
  best upcoming riding conditions.
- Tests for camera and ruler geometry (`test/scene.test.js`).

- Nine more California and Nevada resorts, including Sierra-at-Tahoe, Mt. Rose, Boreal, Homewood and June Mountain (144 in total).
- The scene is framed tightly, with the rider about two thirds of the frame, after the hand sketch.
- On phones the scene fills about half the screen. The resort name, new-snow number and estimated quality sit in a compact header above it; the timeline, depth line and details sit below.

- Explore map: shaded terrain drawn from elevation tiles in the app's colours, state and province lines (US, Canada, Australia, Brazil, China, India, Indonesia, Russia, South Africa), major lakes and rivers, and country and state names. The map now uses the standard web-map projection so terrain lines up.

- Explore map restyled to match the scene artwork: flat colour bands for elevation with soft contour edges and two-tone shading, seasonal snow on the terrain (an illustration by latitude, elevation and date, not snow data), small decorative conifers on mountain slopes, and the scene's sky blue, snow lavender, pine teal and navy.
- Resort markers are rounded cream badges with a navy outline; snow piles on top of each badge with new snow or, in the new Depth view, model snow depth.

- Forecast screen: Snow report and Webcams buttons under the timeline. Nine resorts link straight to the resort's own page; the rest open a web search.

### Changed
- The app is now called Waddle (it was Driftline). Saved favorites, alerts and settings carry over.
- Navigation is three sections: Explore, Forecast, Favorites. Settings moved behind the menu button.
- The resort page is now the Forecast screen: a large new-snow number, estimated quality, the scene, the
  chart, and everything else in expandable sections.
- Explore: tapping a marker opens a preview card; search and filters open as sheets. Markers show
  conditions now and new snow over a chosen window (24 hours, 3 days, 7 days).
- Compare now lives in Favorites and compares your saved resorts.
- Larger type and touch targets throughout.

### Removed
- The mountain cross-section view, replaced by the snow scene.
- Map time-scrubbing, the terrain overlay and the separate Compare list. The map now always shows the present.
- The "clear and calm" and "light wind" map filters and the summit-elevation filter.

### Not in this version
- The Apple Watch app, iPhone app, widgets and complications. They need a Mac with Xcode.
- Resort feeds (lifts, terrain, official reports, webcams), push notifications, accounts and sync.
