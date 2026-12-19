# Recipe Data Audit

Cross-check of the 142 official `.NP3` files in `Nikon Creators/` and `Color Grading/` against Nikon Imaging Cloud's public release metadata (`https://imagingcloud.nikon.com/recipe/release`, 151 recipes total as of December 2026).

All 279 `.NP3` / `.NCP` files in this repository parse cleanly as valid Nikon Picture Control TLV streams (`0` parse errors; 278 are version `0310`).

## Summary

- **135 / 142** official `.NP3` files match Nikon Imaging Cloud's published tone/color sliders (`contrast`, `highlight`, `shadow`, `whiteLevel`, `blackLevel`, `saturation`), `mid_range_sharpening` (`0x1600`), and custom tone curve presence (`gamma`) — including the 3 source files listed below (`CineBias_RED.NP3`, `RoseOldFilm_hinano.NP3`, `SunkissedCool_Julia.NP3`).
- **5** official `.NP3` files are byte-identical (outside the 20-byte `0x0200` name tag) to another recipe and do **not** match their own published sliders.
- **2** files (`CineBias-CC.NP3` / `CineBias-WC.NP3`) form a byte-identical pair (1-byte diff `'C'`/`'W'` at offset `33`) while carrying opposite official descriptions and different published sharpening/clarity values.
- **9** newer official recipes (published `2026-10-14` and `2026-11-27`) are not yet present in this repository.
- **0 / 142** official preview image URLs in `Preview All Recipes.md` are still valid (all signed CloudFront URLs expired on `2026-08-18T05:32:03Z`).

The existing `.NP3` files are intentionally left in place here so downstream consumers (such as converter tools referencing file paths) do not break before valid re-exports from NX Studio are available.

## Byte-Identical Clones With Mismatched Official Sliders (5)

Every byte after the `0x0200` name field (offset `24..43`) is identical to the file listed in **Copied From**.

| File | Copied From | Official Sliders (Expected) | `.NP3` Sliders (Actual) |
| --- | --- | --- | --- |
| `Nikon Creators/VINTAGE_FILM_Ludwig.NP3` | `CineBias_RED.NP3` | `con=-16`, `hi=+56`, `sh=-23`, `wl=+45`, `bl=+6`, `sat=+12`, `mid=+1.00` | `con=-50`, `hi=-15`, `sh=-15`, `wl=0`, `bl=0`, `sat=-40`, `mid=0.00` |
| `Nikon Creators/Catgrain_yw.NP3` | `CineBias_RED.NP3` | `con=+19`, `hi=-33`, `sh=+17`, `wl=+35`, `bl=-29`, `sat=-25`, `mid=+1.00` | `con=-50`, `hi=-15`, `sh=-15`, `wl=0`, `bl=0`, `sat=-40`, `mid=0.00` |
| `Nikon Creators/CafeCat_yw.NP3` | `CineBias_RED.NP3` | `con=-24`, `hi=-11`, `sh=+33`, `wl=+28`, `bl=-25`, `sat=-14`, `mid=+1.00` | `con=-50`, `hi=-15`, `sh=-15`, `wl=0`, `bl=0`, `sat=-40`, `mid=0.00` |
| `Nikon Creators/PrimaryPop_Gilmar.NP3` | `RoseOldFilm_hinano.NP3` | `curve=False`, `con=+50`, `hi=+40`, `sh=-50`, `wl=+15`, `bl=+15`, `sat=-10`, `mid=+1.00` | `curve=True`, `con=0`, `hi=0`, `sh=0`, `wl=0`, `bl=0`, `sat=-5`, `mid=+3.75` |
| `Nikon Creators/SunkissedWarm_Julia.NP3` | `SunkissedCool_Julia.NP3` | `bl=-18` (with `con=-10`, `hi=-76`, `sh=-79`, `wl=-83`, `sat=0`) | `bl=+17` |

The three source files (`CineBias_RED.NP3`, `RoseOldFilm_hinano.NP3`, `SunkissedCool_Julia.NP3`) match their own official sliders.

## Identical Curve Pair Requiring Re-Export Check (1)

| File A | File B | Diff | Notes |
| --- | --- | --- | --- |
| `Nikon Creators/CineBias-CC.NP3` | `Nikon Creators/CineBias-WC.NP3` | 1 byte (`'C'` vs `'W'` at offset `33`) | Both use custom curves (`gamma`) and `sat=-5`. Official `CineBias-CC` (*Noir Vibes*) reports `quickSharp=-1.00`, `sharpening=0.00`, `mid=0.00`, `clarity=0.00` (cool cyan look, muted warm tones); `CineBias-WC` (*Grit & Glow*) reports `sharpening=+1.25`, `mid=+0.25`, `clarity=+1.00` (vivid orange/red highlights). |

## Missing Official Recipes (9)

- **2026-10-14 (2)**:
  - `Mid-Spring by Yinukhi` (`Mid-Spring_Yinukhi`)
  - `Mate Film by Choi matae` (`MateFilm_Choi matae`)
- **2026-11-27 (7)** (also tracked in issue #6):
  - `Blue Hour by Rafaelle` (`BlueHour_Rafaelle`)
  - `La Mer by Lou Jasmine` (`LaMer_LouJasmine`)
  - `Mellow Glow by Monamin` (`MellowGlow_Monamin`)
  - `Memory Reverie by hiromin` (`memory_hiromin`)
  - `Pure Pale by jyota tomonori` (`PurePale_jyota`)
  - `Satoyama by Hiroshi Kikumoto` (`Satoyama_Kiku`)
  - `Yoin by asami` (`Yoin by asami`)

## Export Notes

- **Sharpening (`0x0A00`) and clarity (`0x0B00`)**: Most official `.NP3` files store `0xFF` (unspecified) for both tags, while `mid_range_sharpening` (`0x1600`) is preserved and matches Nikon Imaging Cloud on `138 / 142` files (the only 4 mismatches are `VINTAGE_FILM_Ludwig`, `Catgrain_yw`, `CafeCat_yw`, and `PrimaryPop_Gilmar` above).
- **Expired preview URLs**: All 142 signed CloudFront URLs in `Preview All Recipes.md` expired on `2026-08-18T05:32:03Z`.
- **Active D-Lighting**: All 9 RED `CineBias` recipes set `activeDLighting` to `checked=False` on Nikon Imaging Cloud; the High/High+ recommendation only appears in the creator notes.
