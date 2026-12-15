# TWIN ATLAS v1 · Acceptance report

- 240 scenes across 12 districts, 20 per district.
- 2,000 differences across 12 types. Easy 80 × 5, medium 80 × 8, hard 80 × 12.
- 240 props with 240 drawing functions, 720 stars, 48 medals, 8 modes and 4 tools.
- Single-file game source in `game/index.html` weighs 148,293 bytes (148.293 KB, 144.82 KiB).

| Difference type | Count |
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

**Automated validation passed 240/240 scenes.** `Atlas.verify()` checked clickability and non-overlapping hit zones. Before time-of-day lighting, the two images matched outside the hit zones at 1× and 2×.

In offline Chromium, scene 197 opened directly on the twin boards. Alternating clicks on both sides took FOUND from 0/12 to 12/12 and LEFT from 12 to 0. The results screen and replay worked with zero network requests and zero page errors.
