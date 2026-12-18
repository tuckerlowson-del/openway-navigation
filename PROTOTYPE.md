# OpenWay: early navigation prototype

OpenWay is an original mobile-first map and route-preview prototype. It is not affiliated with Google or Waze and does not use their brand assets or sounds.

## What works in the current search branch

- OpenStreetMap map tiles through Leaflet, with visible attribution.
- A deliberate device-location request, then Photon place/address search. Search labels use available venue and address fields, duplicate results are removed, and results can be ranked by straight-line distance from the approximate device location. Distances can be shown in kilometres or miles.
- An OSRM driving-route preview with estimated road distance, time, and a basic list of route steps. A short original synthesized tone plays after a result is selected or a route preview is ready.
- A GitHub Actions debug APK build that packages this same web prototype in an Android WebView. The APK is a development artifact, not a production-signed release, and has not been verified on a physical phone.

## Important limitations

- Photon search returns a limited set of matches for the query, not a complete directory of nearby businesses. Sorting only ranks those returned matches; it does not prove that the nearest business was found. Place names, house numbers, and coordinates depend on provider data and can be missing or wrong. An exact-address result is not guaranteed.
- The displayed search distance is straight-line distance, not driving distance. Route time and distance are estimates and exclude live traffic.
- This is not active navigation: there is no spoken turn-by-turn guidance, background GPS tracking, rerouting, lane guidance, live traffic, incident reporting, arrival tracking, offline support, place photos, or reviews. The route-step list is only a preview. Do not operate the prototype while driving.
- The starting map view is Johannesburg and does not represent the device location. GPS is requested only after tapping My location; browser geolocation requires HTTPS or localhost.
- Searches are sent to Photon and include approximate coordinates as an optional search-area bias when location is available. Routing sends the origin and destination to OSRM. Map tiles reveal the viewed area and IP address to the tile service. Review provider policies before use.
- Public tile, search, and routing services are community/demo infrastructure, not unlimited production services. Internet access is required; no uptime is guaranteed. Preserve OpenStreetMap attribution and choose compliant, sustainable providers before distribution.
- The debug APK artifact is available from the successful [Android Actions runs](https://github.com/tuckerlowson-del/openway-navigation/actions/workflows/android.yml?query=branch%3Afeature%2Fsearch-nearest). It is for testing only; its build result does not establish correct behavior on a phone or suitability for real-world navigation.

## Running the web prototype

Serve `index.html` over HTTPS or localhost with internet access and grant location permission when requested. The GitHub source view itself is not a running app.

## Next work before road use

Test the APK on a real device; improve address/provider coverage; add spoken guidance and safe active-navigation state; validate routing, location changes, permissions, accessibility, and failure states; and select sustainable data providers. Do not distribute this as a road-ready navigation app until those steps are complete.
