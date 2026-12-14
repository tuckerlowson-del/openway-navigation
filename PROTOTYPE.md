# OpenWay: early navigation prototype

OpenWay is an original mobile-first web prototype inspired by common navigation interfaces. It is not affiliated with Google or Waze and does not use their brand assets or sounds.

## Current features
- OpenStreetMap map via Leaflet; visible attribution.
- Explicit location request, submitted destination search through Photon, and driving route preview through OSRM.
- Estimated distance, time, a simple list of route steps, and an original synthesized confirmation tone.

## Important limitations
- This is a web prototype, not an Android APK. No production release or device testing is claimed.
- No active navigation, background GPS, spoken turn instructions, live traffic, incident reporting, rerouting, lane guidance, offline support, or arrival tracking. Route estimates ignore live traffic. Do not operate the app while driving.
- GPS permission is requested only after tapping My location. The starting map view is Johannesburg, not a claim about the device location. HTTPS is required for browser geolocation.
- Destination queries and optionally approximate coordinates are sent to Photon when a search is submitted. Routing sends the origin and destination to OSRM. Loading the map reveals viewed tiles and IP address to OpenStreetMap. External services may process information under their own policies.
- Public tile, geocoding and routing services are demos or community infrastructure, not unlimited production services. Review their usage policies, use compliant identification and caching, and select or self-host suitable providers before distributing this app. Preserve OpenStreetMap attribution.
- Internet and externally hosted Leaflet resources are required. No uptime is guaranteed.

## Running
Serve index.html over HTTPS or localhost with internet access, and grant location permission when requested. The repository is private by default and GitHub source view is not a running app.

## Next work
Choose a sustainable tile, search and routing provider. Add automated tests, real-device validation, accessible design, Android packaging and signing, safe navigation state, voice prompts and correct rerouting before considering an APK for road use.
