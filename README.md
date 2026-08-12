# Spotify Web API — OpenAPI spec

An OpenAPI 3.0 definition of the [Spotify Web API](https://developer.spotify.com/documentation/web-api),
kept aligned with what a **newly registered application can actually call**.

Spotify's own reference still documents endpoints that new apps cannot use:

- the [November 2024 removals](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api)
  (Recommendations, Audio Features, Audio Analysis, Related Artists,
  Featured Playlists, Category Playlists, and more), and
- the endpoints superseded by the
  [February 2026 Web API changes](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide)
  (playlist item management moved from `/tracks` to `/items`; the
  entity-specific save/follow endpoints replaced by the generic library
  endpoints).

This spec omits all of those, so every operation in `openapi.yml` works with
current app credentials — 49 operations across 40 paths as of `v2026.5.31`.

## Provenance

Derived from [sonallux/spotify-web-api](https://github.com/sonallux/spotify-web-api)
release `v2026.5.31` (MIT), which fixes and maintains Spotify's official
OpenAPI definition; this repository additionally strips the operations marked
deprecated there. Spotify is a trademark of Spotify AB; this is an unofficial,
community-maintained description of their public API.
