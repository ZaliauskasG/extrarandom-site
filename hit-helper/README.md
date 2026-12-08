# Pokémon Hit Helper

Pick the pack you're ripping, tear it open, and see every chase card in it with its odds.

## Deploy
1. Copy this whole `hit-helper` folder into the root of the extrarandom.com site repo.
2. Add a homepage entry pointing at `hit-helper/` (title: Pokémon Hit Helper).
3. Push. It's live at `extrarandom.com/hit-helper/`.

No server or build step. Everything is static.

## How it works
- **Pack art:** `packs/<set-id>.webp`. To swap an image, replace the file with the same name.
- **Sets and odds:** the `SETS` list near the top of the script in `index.html`. Each set has its per-pack odds by tier, written as "1 in X packs" (from TCGplayer's published pack-opening studies; Brilliant Stars and Silver Tempest from Card Codex). A single card's odds = the tier's odds × the number of cards in that tier.
- **Card lists and images:** loaded live from the Pokémon TCG API (api.pokemontcg.io). If that has nothing for a set, the app falls back to TCGdex. Results are cached on the phone for 7 days.
- **Search a Pokémon:** the first search checks every pack's card list once (cached for a week afterwards), then matches names. It shows Ultra Rare-or-better cards only.
- **Estimates:** Delta Reign and Shrouded Fable odds are estimates. They show "≈" and a note under the "i" button.

## Adding a new set (e.g. Flowing Fists in February)
1. Save its pack image as `packs/flowing-fists.webp`.
2. Add a line at the top of `SETS`, e.g.
   `{ id:'flowing-fists', name:'Flowing Fists', series:MEGA, year:2027, hrName:MHR, est:true, rates:{ ur:12, ir:9, sir:80, hr:1100 } },`
3. Once real pull rates are published, update `rates` and remove `est:true`.
