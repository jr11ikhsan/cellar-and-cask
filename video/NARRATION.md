# Cellar & Cask — Demo Video Narration (~2:10, 7 scenes)

File: `video/cellar-and-cask-demo.mp4` — 1280×720, 30 fps, H.264 + AAC.
Narration: English TTS (single voice, `/opt/hatch/bin/tts`).
All game actions are REAL transactions on the Gno.land Onyx testnet,
executed 7 Dec 2026 ~01:00 WIB from key `cellar`
(g10an7606vfz45mwy8yvp2qtzahkzyxvlqsp2hpu). Every number below is from
the live realm state (qrender / qeval at the heights shown) and the tx
hashes are the real on-chain hashes. No figure is invented.

## How it was made

Live screen capture is blocked in this build environment (no usable
browser binary reaches the network here — same limitation as the
Sentinel video), so the video shows the realm's real content rendered
as frames from the actual live data: the exact qrender markdown the
gnoweb board serves (fetched live at each step, saved under
`~/workspace/gnome-tavern/video/frames-live/` as HTML) and the real tx
hashes, heights, and quality numbers returned by the chain. This is
NOT a screen recording — but every table, number, and hash on screen
is verbatim from the live realm, and every step shown was executed
on-chain. Re-record against the live site with this script if a screen
recording is preferred — the words and numbers stay the same.

## Transaction log (all real, Onyx testnet, chain onyx-1)

| Step | Call | Tx hash (base64) | Height | Gas used |
|---|---|---|---|---|
| Deposit | DepositFruit(6) | qrFQHaiWEujduYrcqzz43rUxNOTZrd5dDb3jKEHIfOM= | — | 3,091,897 |
| Deposit | DepositGrain(3) | dGedmh/FxiPxqLo2tt+e+G23xEqcXM3GjU9haLooGqQ= | — | 3,175,363 |
| Deposit | DepositSpice(3) | mUZ2gd+IYUWFSvA4FnC1RmCDDjtvSn6ATu1z4sz/tnI= | — | 3,178,644 |
| Brew | Brew(4 Reserve) → cask 1 | qL4z4Lh3QAJ4YLS9ItXMEmP0TETDlqwpO6z2b/K/gAY= | 1671366 | 4,179,287 |
| Brew | Brew(1 Cider) → cask 2 | hNMIPiwt1pM4IZ+h49+LDXhhKqnNgFen81Fpy/ZUKAU= | 1671368 | 4,276,329 |
| Seal | SealCask(1) | ST+dnvIjl3e4J3x52IlXM/Q9REVl5bzE3YOPBN98LNk= | 1671373 | 2,375,558 |
| Seal | SealCask(2) | hPtCIjbVl1CyKJGY/xmMKnoiiB+jFAttwf3gScRg3ws= | 1671374 | 2,375,558 |
| Rotate | RotateCask(1) age 19 | 4fGRgL0c9rTFDmJ5DMhHkmMMW5C+R80k5VW9ApjGEHg= | 1671392 | 2,384,836 |
| Rotate | RotateCask(2) age 20 | JZ4eLwqIt0WImr7DnWwhTdGknSPrryvQE5pUBhTAWCo= | 1671394 | 2,384,836 |
| Harvest | HarvestCask(1) → drink 1 | ccN5I4cFLoTLNmU802pMB/kICS0FxWX1MahYhm+135Q= | 1671399 | 4,497,132 |
| Harvest | HarvestCask(2) → drink 2 | Rwk2EsLDocZL4flPeKC/WQcyr46K5M7p080q9Ok+YPg= | 1671401 | 4,552,561 |
| Transfer | TransferDrink(2 → g1jf3xq3yu…) | dDV/qOStf2sVtZpZ4Q1jF6KXji0VdNZ/b7zaUFaeqc0= | 1671409 | 2,355,121 |
| Serve | ServeDrink(1) → badge 1/3 | Np/FU7vFYyWZ88YYELGUhI6t21JgEwZC1xcBrnI/tEs= | 1671411 | 3,858,908 |

Quality math (verified live): Reserve age 26 → 70 + 1 (aging) + 15
(rotation, age 19 in [10,60]) = 86 Rare. Cider age 27 → 40 + 1 + 15
(rotation, age 20) = 56 Fine. Final board: 0 casks · 1 drink ·
0 legends · badges 1. Demo cost 420,800 ugnot (~0.42 GNOT);
balance after demo 95,746,600 ugnot. Deploy tx (earlier):
Chu0RR5lOJMAFPlKTs9EBCpm4so2cgQrLugj6w4hpd8=, block 1671251.

## Scenes

### 1 — Title (0:00–~0:14)
> Cellar and Cask. An on-chain fermentation cellar, built on Gno.land
> for the Gnome Tavern hackathon. Everything you are about to see
> happened on the Onyx testnet — real transactions, real state, no
> simulations.

### 2 — The cellar (recipes + quality math)
> Here is the idea. You stock a pantry, brew a recipe into a cask,
> seal it, and the maturation clock starts — counted in blocks, not
> minutes. Rotate the cask exactly once, at the right moment, then
> harvest a drink. Quality is the recipe base, plus aging, plus the
> rotation bonus. Only the Reserve can reach Legendary.

### 3 — Deposit + brew
> First, the pantry: six fruit, three grain, three spice — three
> transactions on chain. Then two brews: a Golden Reserve, and an
> Apple Cider. Two casks now sit in the cellar, unsealed.

### 4 — Seal + rotate
> Both casks are sealed — the clock starts at block one million, six
> hundred seventy-one thousand, three hundred seventy-three. Nineteen
> to twenty blocks later, still inside the sweet window of ten to
> sixty, each cask is rotated once. That single decision is worth plus
> fifteen quality — but only if the timing is right.

### 5 — Harvest
> At age twenty-six blocks, the Reserve is harvested: base seventy,
> plus one for aging, plus fifteen for the rotation — quality
> eighty-six, Rare. The Cider, harvested at age twenty-seven, comes
> out at fifty-six, Fine. Two real drinks, minted by the chain itself.

### 6 — Transfer + serve
> The Cider is passed to a second player — a real on-chain transfer.
> And the Reserve goes to Barkeep Bruni. Rare or better earns a quest
> badge: one of three toward Tavern Legend.

### 7 — Outro (final board)
> The final board: zero casks aging, one drink poured, one badge
> earned. Cellar and Cask — the whole game lives in the realm,
> rendered by gnoweb, with no separate frontend. Built for Gnome
> Tavern.
