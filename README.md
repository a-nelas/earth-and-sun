# Earth & Sun

An interactive 3D view of the Earth, Sun and Moon in their true positions for any moment (the Moon is off by default; toggle it with the moon button), centred on a chosen location (default: Lisbon).

- Sun and Moon positions computed in the browser (NOAA/Meeus algorithms), with eclipse shadows on the globe and a red Moon during lunar eclipses
- Sun elevation, azimuth, clear-sky light levels, twilight times, moon phase, moonrise and moonset, each with a short explanation
- Year calendar of daylight and twilight in local clock time, with exact daylight-saving changes for any IANA time zone, moon phases, solstices and equinoxes, and pinned days to compare

## Run locally

The page loads its textures over HTTP, so serve the folder rather than opening the file directly:

```
python -m http.server 8765
```

Then open http://localhost:8765.

## Controls

Drag to rotate, scroll to zoom, right-drag to pan, double-click the globe to move the location.
Keys: Space play/pause · ←/→ ±1 hour (Shift: ±1 day) · N now · F follow · C centre on location · S Sun and orbit · M show/hide the Moon · Shift+M go to the Moon · P pin day.

Earth textures: NASA Blue Marble and Black Marble (public domain), via the three-globe package. Moon texture from the three.js examples.
