# Flutter venue amenity filters and MapLibre state

## Supported filters

The `VenueAmenityFilterController` uses the `amenities` URL query parameter.

| Enum | URL value | Label |
|---|---|---|
| `VenueAmenity.quietZone` | `quiet-zone` | Quiet Zone |
| `VenueAmenity.gigabitWifi` | `gigabit-wifi` | Gigabit WiFi |
| `VenueAmenity.powerOutlets` | `power-outlets` | Power Outlets |

Values can be repeated or comma-separated. Parsing trims whitespace, ignores case, converts underscores to hyphens, removes duplicates, and ignores unsupported values.

## URL synchronization

The GoRouter `/venues` route reads `state.uri.queryParametersAll`, preserving repeated query parameters. `queryParametersWithSelection` updates the `amenities` values while preserving unrelated parameters. An empty selection removes the `amenities` parameter.

## Persistence

The optional `AmenityFilterPreferencesStore` abstraction supports local preferences. `SecureStorageAmenityFilterPreferencesStore` stores a JSON array under `worksphere.venue_discovery.selected_amenities`. Clearing the selection deletes the stored value. Explicit non-empty URL selections take precedence over saved preferences. A local change during restoration prevents a late restore from overwriting it.

## Filtering behavior

`filterVenues()` uses AND semantics: a venue must satisfy every selected amenity. An empty selection returns all supplied venues. Explicit capability fields take precedence over fallback measurements and labels.

| Filter | Fallback behavior |
|---|---|
| Quiet Zone | Average noise below 50 or `quiet-zone` label |
| Gigabit WiFi | Average WiFi speed at least 1000 or `gigabit-wifi` label |
| Power Outlets | `power-outlets` label |

## Query state and debounce

The amenity filter controller does not use a time-based debounce. It uses monotonically increasing request IDs to prevent stale asynchronous results from replacing newer results. `beginFilterQuery()` starts a request, `cancelInFlightQueries()` invalidates outstanding requests, and `commitFilterQueryResults()` accepts only the active request ID. Late results after disposal are ignored.

The MapLibre viewport controller has a separate debounce of 350 ms by default. Viewport changes cancel and reschedule the pending fetch. `refreshNow()` fetches immediately. Request generations prevent stale viewport responses from replacing newer map results.

## MapLibre integration

`VenueMapView` reads the visible map region and zoom when the map is created and when the camera becomes idle. It updates `VenueMapController`, which fetches venues for the current viewport and category. The view applies `filterVenues()` before rendering markers and clusters.

Marker taps select a venue; cluster taps select the cluster members and animate the camera towards the cluster center. A bottom-sheet preview displays the selected venues. Dismissing the sheet clears map selection.

## Lifecycle

The amenity controller ignores stale query results after disposal. The map controller cancels its viewport debounce timer and invalidates pending fetch generations. The map view removes listeners and disposes its controller when replaced or removed.
