# Project status — what is shipped

The source of truth for what the app does **in the store build**. Keep it current: a PR that
ships or removes a feature updates this file in the same change. Store copy lives in
[store-listing.md](store-listing.md); the release process in [release.md](release.md).

## Shipped (v1)

- **Episode library** — every episode, grouped by season
- **Bilingual synced transcripts** — Farsi + English, following playback
- **Full-text search** — across every transcript
- **Tap-to-define glossary** — blockchain terms explained inline
- **Chapters** — jump between topics
- **Bookmarks / resume** — bookmark an episode or a timestamped moment with a note; pick up where
  you left off
- **Player** — stream audio or video, with archive.org as the audio fallback. Whenever YouTube is
  the source, its player is shown on screen at full size, in Audio mode as well as in Video mode.
- **Offline downloads** — audio for every episode, video where an archive.org video exists
- **Light / dark themes + RTL** — full right-to-left Persian interface
- **Deep links** — Universal Links (iOS) / App Links (Android)
- **Coin flip** — opened from a visible, labelled button at the end of Settings → About. That
  button is its only entry point.
- **Website + content pipeline** — with a CI drift guard against stale derived content

Since v1.1.0 the layout also adapts to iPad and large Android tablets / foldables: content sits in
a centred, max-width column (see `src/theme/responsive.ts`) instead of stretching edge to edge.

## Accounts, backend and data

The app has no login and no accounts. In every build there is:

- **NO** sign-in UI
- **NO** account creation
- **NO** Supabase client or any other backend SDK
- **NO** user data collected
- **NO** feature flags

## Store compliance snapshot (v1)

| Item                    | Status                                                              |
| ----------------------- | ------------------------------------------------------------------- |
| Apple App Privacy       | **Data Not Collected**                                              |
| Google Play Data Safety | **No data collected or shared**                                     |
| Account deletion        | Not needed — there are no accounts                                  |
| Sign in with Apple      | Not required — no third-party login is shown                        |
| Donations               | Kept: external Stripe link (`buy.stripe.com`), opens in the browser |

## Roadmap (future versions)

- **Archive.org, remaining work** — audio already falls back to each episode's
  archive.org item (`archiveAudioUrl`, resolved at build time; see `audioSourceFor` in
  `src/player/controller.ts`), and downloads use it (audio for specials, `archiveVideoUrl`
  for offline video). Still open: stream `archiveVideoUrl` when YouTube is unavailable, and
  surface the item as an alternative download / view link on the episode screen and share
  sheet.
- **MCP server** — expose the podcast corpus (episodes, transcripts, glossary, search) as an
  MCP server wrapping `content/`, so agents can query the show without the app.
