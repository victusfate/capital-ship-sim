# Capital Ship Battle Sim

A small browser prototype of capital-ship fleet battles, built in 2026. It is a standalone experiment, not a commercial game, and it is unrelated to any game sold on Steam.

Play: https://victusfate.github.io/capital-ship-sim/

Single-player only for now. Multiplayer needs a signaling server again (see below).

`sim.js` is the prebuilt bundle and `sim.css` its stylesheet.

## Multiplayer: needs a signaling server

Matches are peer-to-peer over WebRTC, up to 7v7 (a host plus 13 guest seats). Peers find each other through a small
"mailbox" that holds WebRTC offer/reply blobs under a 4-character room code. That mailbox used to run as a Cloudflare
Pages Function on the site that first hosted the sim. It was dropped when that site was rebuilt, so `/api/signal`
no longer exists and multiplayer cannot connect. GitHub Pages serves static files only, so it cannot host the mailbox.

### What the client expects

The bundle calls the relative path `/api/signal` (constant `MAILBOX` in `src/net-signaling.ts` and
`src/net-star-signaling.ts` of the original source).

| Request | Meaning | Responses |
|---|---|---|
| `HEAD`/`GET /api/signal/<code>` | Is this room code taken? | 200 taken, 404 free |
| `PUT /api/signal/<code>/<seat>/<kind>` with JSON `{"blob": "<string>"}` | Store a blob | 204, or 400 on bad input |
| `GET /api/signal/<code>/<seat>/<kind>` | Fetch a blob | 200 `{"blob": "..."}`, or 404 not yet |

- `<code>`: 4 characters, `[a-z0-9]`. `<seat>`: an integer from 1 to 13 (the host is seat 0 and never stores).
- `<kind>`: `offer`, `reply`, `state` (host match snapshot for rejoin) or `rejoin`. The server and client lists must
  match: an older server that only knew `offer`/`reply` silently broke rejoin.
- Blobs live 10 minutes (`expirationTtl: 600`) and are keyed `sig:<code>:<seat>:<kind>`. No game state is kept.

### Bringing it back

1. Host the original handler (`web/functions/_signal.ts`, 72 lines, plus `web/functions/api/signal/[[path]].ts`
   and its test `web/tests/signal.test.ts` in the original source) as a Cloudflare Worker on the free tier, with a
   Workers KV namespace bound as `SIGNAL`. With no binding it answers 503.
2. Because this page is on a different origin, add CORS headers (`Access-Control-Allow-Origin` for this site,
   methods `GET, HEAD, PUT, OPTIONS`, header `content-type`) and answer `OPTIONS` preflights.
3. Change both `MAILBOX` constants to the Worker's absolute URL, rebuild `sim.js` from the source (esbuild, entry
   `src/main.ts`), and replace `sim.js` here.
4. Test with two browsers: host a match, join by code, then drop and rejoin to exercise `state`/`rejoin`.

The original source and its build script live in the author's archived game repository (`web/src`,
`web/build.ts`); they are not in this repo yet.
