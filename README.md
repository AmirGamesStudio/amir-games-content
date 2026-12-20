# Amir Games Studio Content

Remote content for the Amir Games Studio Android games. The games download these files at runtime, so content can change without a new app release.

Games: Alien Escape, Ring Run, Rope Walker, Qalamkar. More Games lists also Baby Chaos 1 and Spinten.

Website: https://amirgamesstudio.github.io/

## Folder layout

```
amir-games-content/
  shared/
    icons/            game icons used by "More Games" and the website
      alien-escape.png
      ring-run.png
      baby-chaos-1.png
      rope-walker.png
      spinten.png
      qalamkar.png
  alien-escape/
    daily.json                    daily reward table (56 days, then repeats)
    <YYYY-MM-DD>/challenges.json  one folder per 14-day challenge cycle
  ring-run/
    more_games.json
    ...
  rope-walker/
    challenges.json, levels.json, economy.json, difficulty.json, more_games.json
  qalamkar/
    challenges.json, more_games.json, economy.json, features.json
```

Only folders that exist in the repo are used. Check the repo for the current list.

## How the games use it

- Base URL: `https://raw.githubusercontent.com/AmirGamesStudio/amir-games-content/main/`
- Alien Escape reads the same files through GitHub Pages: `https://amirgamesstudio.github.io/amir-games-content/`
- Each game fetches its own folder at launch and then periodically.
- Every file is validated. Priority: valid remote file, then the last good cached copy, then the copy bundled in the app. A broken file is ignored, so a bad upload does not crash the games.
- Files are data only (JSON and images), never code.

### Old app versions

App versions released before the account move still read from the old repository (`amirhosseinh73/amir-games-content`). Do not delete or rename it. Until those versions are no longer in use, push every content change to both repositories.

## Icons (`shared/icons/`)

- One PNG per game, square, 512 x 512, the same as the Play Store icon.
- File names are lowercase with hyphens, as listed above.
- Max 512 KB and 1024 px per image (games ignore larger files).

### Replacing an icon

1. Upload the new file with the same name, or a new name.
2. Raise `icon_version` for that game in `more_games.json`. Games cache icons by id and version, so without this, phones keep the old one.
3. The website loads icons directly, so it updates by itself (GitHub may cache for a few minutes).

## more_games.json

```json
{ "version": 1, "games": [
  { "id": "alien-escape", "name": "Alien Escape", "package": "com.amir.games.alienescape",
    "status": "available", "icon": "shared/icons/alien-escape.png", "icon_version": 1 },
  { "id": "spinten", "name": "Spinten", "package": "com.amir.games.spinten",
    "status": "coming_soon", "icon": "shared/icons/spinten.png", "icon_version": 1 }
] }
```

- `status`: `available` shows a Play button, `coming_soon` shows a muted label.
- `icon` is a path inside this repo. `icon_version` is an integer.
- Max 12 games. When a game is published, change its `status` to `available` and the Play button appears in every game, with no app update.

## Updating content

1. Edit or add the file, keep the JSON valid (check it at https://jsonlint.com or in your editor).
2. Commit to `main`.
3. Open the raw URL in a browser to confirm it is live.
4. Games pick it up on their next fetch (up to about 6 hours, or at next launch).
5. Until old app versions are retired, repeat the change in the old repository too (see "Old app versions").

## Notes

- Do not put secrets or personal data in this repo. It is public and the games read it.
- GitHub is a third party that may see the player's IP address when files are fetched. This is mentioned in the privacy policy: https://amirgamesstudio.github.io/amir-games-privacy/

## Contact

- Email: parisashafiee859@gmail.com
- GitHub: https://github.com/AmirGamesStudio/
