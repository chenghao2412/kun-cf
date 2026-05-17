# Change Log

## 2026-05-17

- Changed `kun-fps.html`.
- Increased the player's visual draw radius from the collision radius `18` to a separate `visualRadius` of `32`.
- Kept collision radius unchanged so gameplay difficulty is not affected by the larger icon.
- Verification:
  - Extracted the inline script and ran `node --check` successfully.
  - Opened `http://127.0.0.1:8017/kun-fps.html?visual=1` in Playwright.
  - Confirmed `CFG.player.radius` remains `18`, `CFG.player.visualRadius` is `32`, and a skin image still loads.

## 2026-05-17

- Changed `kun-fps.html`.
- Added all files from `assets/kun-assets/sounds` to the shooting sound selector.
- Added all image files from `assets/kun-assets/images` to the player skin selector.
- Verification:
  - Extracted the inline script and ran `node --check` successfully.
  - Opened `http://127.0.0.1:8017/kun-fps.html?assets=1` in Playwright.
  - Confirmed the shooting sound selector has 59 options and the skin selector has 25 options.
  - Loaded `assets/kun-assets/images/15.png` successfully as a player skin.
  - Triggered `playSound('shoot')` with `assets/kun-assets/sounds/cai.wav` selected and saw no new console errors.
- Note: Browser console still reports a non-blocking missing `favicon.ico`.

## 2026-05-17

- Changed `kun-fps.html`.
- Added a roguelite level-up loop: kills grant XP, leveling pauses combat and shows three random upgrade choices.
- Added upgrades for extra bullets, fire rate, bullet speed, damage, movement speed, max HP, and magazine size.
- Added HUD elements for level, XP progress, and recent selected upgrades.
- Verification:
  - Extracted the inline script and ran `node --check` successfully.
  - Opened `http://127.0.0.1:8017/kun-fps.html?rogue=1` in Playwright.
  - Triggered XP gain and confirmed the level-up menu appears with three choices.
  - Clicked an upgrade and confirmed the game returns to `playing` and the selected stat changes.
  - Set `extraBullets = 2`, fired once, and confirmed one shot creates 3 bullets while consuming 1 ammo.
- Note: Browser console still reports a non-blocking missing `favicon.ico`.
