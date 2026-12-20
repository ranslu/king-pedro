# King Pedro online server

A Cloudflare Worker + Durable Object that runs the authoritative game engine
for online multiplayer. Each room is one Durable Object instance, keyed by a
4-letter room code. It holds the real deck/hands in memory and only ever
sends a connected player their own cards — opponents' hands are redacted to
empty placeholders before being sent over the wire, so there is nothing to
find even by inspecting network traffic in devtools.

`src/rules.js` is a copy of the pure game-rule functions embedded in
`../king-pedro-table.html`'s `<script>`. If you change scoring, bidding, or
trump rules, change both copies.

## Redeploying

```
cd server
npx wrangler login      # one-time, opens a browser to authorize your Cloudflare account
npx wrangler deploy
```

The deployed URL is hardcoded as `SERVER_URL` near the top of the `<script>`
in `king-pedro-table.html` — update it there if you ever deploy under a
different Worker name/subdomain.

## Known limitation

If two players connect to a brand-new room within the same ~100ms window
(only realistic if two people click "Join" at the exact same instant), the
game can occasionally stall waiting on a connection race. It never leaks
hidden card data when this happens — worst case is the game doesn't
progress and someone needs to create a fresh room. Real usage (typing in a
4-letter code takes at least a second or two) doesn't hit this.

The AI seats use the same look-ahead card play as the table (`smartPlay` and `aceSignal`, copied at the end of `src/rules.js`), so online opponents play exactly like device ones. About 4 ms of CPU per AI play, roughly 1.4 s per all-AI game, well inside the Durable Object limit of 30 s CPU per invocation. Copy any change to that code from `../king-pedro-table.html`.

AI bidding uses the same rules as the table (`safeBid`, `aiBid` and the bid memory in `src/rules.js`): honest hand value, partner read and trust, King hope, and one faith roll per hand as the only randomness. The table keeps its bid memory in the browser; each online room keeps its own in memory (`createBidMemory()`), so it starts fresh with every new room.
