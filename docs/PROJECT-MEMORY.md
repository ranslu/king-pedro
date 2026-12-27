# King Pedro - Project Memory & Adjustments

Snapshot exported from Randy's Claude memory on 2026-10-10 so the rules and design decisions live in the repo.
Source of truth for code is the repo; this file records intent and decisions.

## Identity / culture
- Ukrainian-Canadian trick-taking card game. Strictly Ukrainian identity, never Polish.
- Theme: Ukrainian wood/linen palette with red + blue vyshyvanka accents.
- Targets: browser table UI (single-file HTML), Kotlin core, Android scaffolding, Google Play.

## Characters (seat / style)
- Joe - aggressive, South / seat 0
- Grace - cautious, West / seat 1
- Jean - prairie flavour, North / seat 2
- Steve - chaos, East / seat 3
- Teams: Joe + Jean = Team 0; Grace + Steve = Team 1
- 14 bark trigger categories per character; tribute-character template for family photos.
- Character files (characters.json, CharacterProfile.kt, BarkLibrary.kt, CharacterVoiceEngine.kt, CharacterSelectScreen.kt, character-select.html) are in Google Drive: King-Pedro/Assets.

## Rules confirmed by Randy
- Deal: dealer deals clockwise in sets of three until hands are set; remainder is set aside as a stock. Bidding, then trump is picked. Dealer then deals the stock again clockwise in sets of three; this second round starts with the dealer (not the next player).
- A seat never leads a bare King of trump without holding the Ace, or the Ace having already appeared in play (implemented in KingPedroCore.kt and mirrored in the HTML engine).
- Trump pass rule (final): a player holding one or two trump may pass ALL of them to their partner (no partial acceptance). The exchange happens once, right before the partner leads their first card of the hand. If it pushes the partner over their normal trump limit, the excess trump are laid together into the first trick as the partner's play for that trick. Highest trump among them wins as usual, but only the single highest excess card can be a point card - any point card buried beneath it is dead and scores nothing.
- Trump pass is secret (Dec 27 2026): only the two partners see it. Opponents and spectators see a plain fold (same bubble and "X folds." line as a no-trump fold), and no AI counts passed trump as known. Excess trump laid into the first trick stay face-up for everyone. Done in the table, docs/index.html, server (redactForSeat turns `passt` into `fold` for other seats) and KingPedroCore.kt.
- Leading with more than six trump: the leader fans out every trump beyond the first six face-up on the table next to the trump card they actually lead with. All other players must be able to see every trump laid out alongside the trick being played - none may be buried or hidden in the fan.

## AI design
- PlayerMemory.kt: per-seat CharacterMemory (bidConfidence + playWeights: winEagerness / feedPartnerBias / leadTrumpBias); hybrid learning = automatic small nudge per hand (about +/-2.5%) plus stronger override from Randy's tagged corrections (tagBid / tagPlay, about +/-15%); JSON persistence to king-pedro-memory/.
- Partnership signal (2026-11-18): the declarer's partner leads or plays the Ace of trump early to show where it is (Randy's reports in docs/BAD-PLAYS.md).
- Bidding uses an expected-tricks / points model (14-slot trump ladder, win probability by stack position), scaled by learned bidConfidence.
- Tier 1 enhancements (2026-09-26): 1A hand-strength evaluation (0.0-1.0), 1B positional weights (LEADER / MID_HAND / CLOSER), 1C partner-signal inference from the partner's last 5 bid/outcome pairs. Integration steps: docs/INTEGRATION_GUIDE.md.

## UI adjustments (king-pedro-table.html)
- Mobile-first pass: much bigger cards on phone; perspective rotation so the human's seat is always south/bottom and partner north/top.
- Partners shuffle randomly each new game by default; setup-screen seat toggle overrides for that game.
- Persistent "who won the bid + points" badge once trump is set; bidder name and each seat's pass status shown during bidding.
- Smaller, repositioned bid-amount box plus a separate larger trump-suit picker; button-contrast fixes.

## Companion tools
- King Pedro Trick Tracker (single-file HTML, same theme) for tracking a live/physical game, updated to the final trump-pass rule. Published as a Claude artifact; copy in Drive King-Pedro/Assets.
- "King Pedro - Player Strategy Guide" Claude Doc (bidding, trump, leading, partner play, dos/don'ts).

## Where the code lives
- **GitHub `ranslu/king-pedro`, branch `master`, is the source of truth.** The live game is served from it (GitHub Pages) and the server deploys from it. Google Drive `King-Pedro/Assets` holds backup copies only.
- The Geekom is a local copy, not the master: pull from GitHub before editing there, and push changes back the same day. Anything only on the Geekom is not backed up.
- Bad-play reports and every game are saved to the online server and copied nightly into `data/archive/`; compiled findings are in `docs/BAD-PLAYS.md`.

## Local Geekom notes (a copy of GitHub)
- Checkout: C:\Users\rslus\king-pedro. Desktop shortcut points at king-pedro-table.html using assets/king-pedro.ico.
- archive/geekom-intellij-2026-09-27/ holds the older IntelliJ-project copies of the Kotlin sources (package com.example.kingpedro, MemoryCard naming) and the 2026-09-17 table snapshot. Repo root KingPedroCore.kt / PlayerMemory.kt are the newer synced versions.
- Default branch is master. GitHub Pages serves docs/ at https://ranslu.github.io/king-pedro/.

## Deploy & tooling (2026-10)
- Server auto-deploys from GitHub Actions (`Deploy server` workflow, Wrangler 4) on merges to master that touch `server/`. Needs repo secret `CLOUDFLARE_API_TOKEN` (Edit Cloudflare Workers template); Cloudflare account ID `bde850cba97016ca70abc5a9a41cfe1f` is in the workflow. Worker: `king-pedro-online`.
- Online server AI now matches the table: bare-King-of-trump rule and the fitted bidding model (PRs #4, #5).
- Geekom desktop/Start shortcut "King Pedro" opens https://ranslu.github.io/king-pedro/ (Target: `C:\Windows\explorer.exe https://ranslu.github.io/king-pedro/`). The old `King-Pedro_2\King-Pedro\KingPedro-Launcher.bat` copy is not synced with GitHub.
- Claude Code mods in `.claude/skills/`: `savvy-progress` (`/progress`, live turn tracker), `file-tree` (`/files`, project tree marking files read/edited), `replay-theater` (`/replay`, step through the session's tool calls). `lotto-ready` lives in ranslu/lotto-oracle.

