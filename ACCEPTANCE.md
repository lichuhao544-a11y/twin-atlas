# TWIN ATLAS · Offline acceptance report

The campaign has **240 scenes** in **12 districts**, **2,000 differences**, **720 stars** and **8 modes**. Each district has 20 scenes, 20 unique prop drawings and four medal tiers. The atlas contains 240 collectible props, 48 medals and 4 tools.

## Scene and difference counts

| Difficulty | Scenes | Targets per scene | Total |
|---|---:|---:|---:|
| Easy | 80 | 5 | 400 |
| Medium | 80 | 8 | 640 |
| Hard | 80 | 12 | 960 |
| **All** | **240** | | **2,000** |

| Difference type | Targets |
|---|---:|
| Missing | 165 |
| Added | 162 |
| Color shift | 165 |
| Moved | 172 |
| Resized | 176 |
| Rotated | 165 |
| Pattern swap | 169 |
| Number change | 161 |
| Shadow lost | 169 |
| Mirrored | 166 |
| Count change | 169 |
| Material change | 161 |
| **Total** | **2,000** |

## Reproduction

Open `game/index.html` offline and run `await Atlas.verify()` in the browser console. The solver passed **240/240 scenes** and verified all 2,000 targets. The per-scene results match the previous edition. The smallest center spacing is 77.03 canvas units. Normal hit circles have radius 36. Enlarged targets stay separate. Before lighting, pixels outside target zones match at both 1× and 2×.

Chromium accepted 2,000 finds on each side in separate runs. Duplicate clicks earned no extra credit. A reload retained 720 stars, 48 medals and 240 cards. The eight modes, four tools, keyboard cursor, settings and replay passed the offline checks with zero HTTP requests and zero page errors.

## Captures

Each PNG is 1280 × 760. To reproduce the wide presentation, open the game with the URL fragment `#folio` on a desktop in landscape. The controls, hit zones and counters operate on the live scene.

| Image | In-game state | Bytes |
|---|---|---:|
| 1-cover.png | Scene 19/240 · Harbor · Breeze Pier · 9/12 found · 3 to find | 167,012 |
| 2-map.png | All 12 districts · 423/720 stars · 21/48 medals | 145,666 |
| 3-report.png | Scene 19 · 12 finds in 16 clicks · 75% accuracy · 4 misses | 104,021 |
| 4-aquarium.png | Scene 179/240 · Aquarium · Otter Square · 3/12 found | 116,810 |

The opening board accepts input immediately. The cover uses one regional hint, a six-find streak and a score of 84,200. All three remaining spots were clicked after capture to verify the transition to results.

## Export

The game source is one HTML file of 161,139 bytes (161.139 KB). The official builder produced 161,340 bytes of dossier text, including the entire HTML and all 240 scene records. All four images decoded to the original PNG bytes.
