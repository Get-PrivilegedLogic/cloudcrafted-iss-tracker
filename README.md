# ISS Tracker

See where the International Space Station is right now, where it is heading and who is on board.

**Live at [cloudcrafted.dev/iss-tracker](https://cloudcrafted.dev/iss-tracker/index.html)**

![The tracker showing the station over the North Atlantic, with its last 45 minutes and next orbit drawn on a satellite map](docs/screenshot.jpg)

## What it shows

- The station's position, altitude and speed, updated every second
- Its last 45 minutes and its next full orbit
- Which parts of Earth are in night
- The country, sea or ocean below
- The current crew and how long each person has been up there
- NASA's live video from the station

## How it works

The tracker is plain JavaScript with no back end and no build step.

It does not ask a server where the station is every second. It downloads the station's published orbit (a two-line element set, or TLE) every two hours and calculates the position in the browser with the SGP4 model. The same calculation, run for past and future times, draws the orbit line. If the first orbit source is down, it tries a second one.

| Part | Source |
|---|---|
| Map | [Leaflet](https://leafletjs.com), with Esri satellite images and labels |
| Orbit data | [Where the ISS at?](https://wheretheiss.at), then [CelesTrak](https://celestrak.org) |
| Orbit maths | [satellite.js](https://github.com/shashwatak/satellite-js) |
| Night shading | [Leaflet.Terminator](https://github.com/joergdietrich/Leaflet.Terminator) |
| Country names | [Nominatim](https://nominatim.org), from OpenStreetMap |
| Crew | [International Space Station APIs](https://github.com/corquaid/international-space-station-APIs) |

## Run it locally

```bash
python -m http.server 8000 -d frontend
```

Then open http://localhost:8000.

The live copy is deployed to S3 and CloudFront from the [Cloud-Resume](https://github.com/Get-PrivilegedLogic/Cloud-Resume) repository. [retrospective.md](retrospective.md) covers the first version, which used AWS Lambda.
