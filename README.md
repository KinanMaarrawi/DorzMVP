# Dorz ride booking prototype

An Android prototype of a ride-booking feature for the Dorz app. I built it during my first internship. It fetches real ride options and prices from the Yango API, and the booking, payment and tracking steps are simulated.

<!-- TODO(Kinan): one line on what Dorz is, if you're happy to say. -->

<!-- TODO(Kinan): add 3-4 phone screenshots (home, map picker, ride options with prices, tracking) as docs/*.png and uncomment the table below. -->
<!--
| Pick a location | Ride options | Tracking |
| :---: | :---: | :---: |
| ![](docs/pick-location.png) | ![](docs/ride-options.png) | ![](docs/tracking.png) |
-->

**Status:** prototype. The feature was not shipped in the Dorz app.

## What it does

- **Choose start and destination** by tapping the map, searching with Google Places autocomplete, picking a saved address, or pasting a Google Maps link (the app reads the coordinates from the URL).
- **Shows live ride options** (classes, estimated prices and wait times) from Yango's `taxi_info` endpoint.
- **Simulated booking flow:** a payment screen with cash or card (card fields are validated, nothing is charged), a confirmation screen, and a tracking screen that animates a car along the real driving route from the Google Directions API.
- **Stores ride history and saved addresses** on the device with Room.

## Why booking is simulated

Yango's API gives price and route information, but it doesn't let third-party apps book rides. The intended production behaviour was to open the Yango app with the route already filled in. For the prototype I built the whole flow inside the app instead, to show the full user journey. The driver details on the tracking screen are hardcoded.

I also asked Uber and Careem for API access but got no reply, and Bolt's API isn't public, so Yango is the only provider.

## Tech stack

Kotlin, Jetpack Compose (Material 3), Navigation Compose, ViewModels, Room, Retrofit with Gson, Google Maps Compose, Places SDK, Google Maps Directions API. Min SDK 26.

## Running it

1. Open the project in Android Studio.
2. Create `app/secrets.properties` (it's git-ignored) with your own keys:

   ```properties
   # Google key needs Maps SDK for Android, Places API and Directions API enabled
   MAPS_API_KEY=your-google-maps-key
   YANGO_API_KEY=your-yango-key
   YANGO_CLID=your-yango-client-id
   ```

3. Run the `app` configuration on an emulator or device.

Ride options need the Yango key and client ID; the maps, search and route need the Google key.

<!-- TODO(Kinan): optional "What I'd do differently now" section. A few honest lines on what you learned here (it was your first real application feature) are worth more to a reviewer than a longer feature list. -->

## Licence

No licence. This code was written during an internship.
