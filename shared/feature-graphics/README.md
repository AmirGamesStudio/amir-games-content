# Feature graphics (shared by all Amir Games)

Upload this folder as `shared/feature-graphics/` at the root of the `amir-games-content` repository (next to `rope-walker/`). Every game's More Games screen reads its pictures from here.

| File | Game |
| --- | --- |
| `alien-escape.png` | Alien Escape (available) |
| `ring-run.png` | Ring Run (coming soon) |
| `baby-chaos-1.png` | Baby Chaos 1 (coming soon) |
| `spinten.png` | Spinten (coming soon) |
| `qalamkar.png` | Qalamkar (coming soon) |

Rules (checked by the game; a picture that breaks them is ignored and the card falls back to the icon, then to the name's first letter):

- The Play Store feature graphic: 1024 x 500 (about 2:1). The card crops to 2:1 with rounded corners, so keep text away from the outer 4 %.
- PNG or JPG only (the game checks the file's first bytes, not the name). The file name may end in `.png` even for a JPG, but matching is clearer.
- At most 1 MB and 1600 px wide.
- When you replace a picture, raise `image_version` for that game in `rope-walker/more_games.json` (and in the other games' files). The game downloads it again and deletes the old copy.

Icons go in `shared/icons/<id>.png`: square, PNG or JPG, at most 512 KB and 1024 px wide, with `icon_version` raised on replacement.
