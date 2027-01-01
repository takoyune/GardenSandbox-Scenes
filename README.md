# GardenSandbox-Scenes

English | [Bahasa Indonesia](README.id.md)

Community episode script (`.bin`) archive for [GardenSandbox](https://github.com/takoyune/GardenSandbox).

## Status

| Metric | Count |
|---|---:|
| Valid scenes in `scenes/` | 1,204 / 1,331 (90.5%) |
| Raw JP archive in `scenes-jp/` | 29 (SHA-256: `scenes_jp_sha256.txt`) |
| Fan-translated from JP in `scenes/` ([TRANSLATED_SCENES.md](TRANSLATED_SCENES.md)) | 4 |
| Missing scenes ([MISSING_SCENES.md](MISSING_SCENES.md)) | 127 |
| Event Story (`20*`) missing | 14 |
| Character Story (`40*`) missing | 26 |
| Memory Story (`50*`) missing | 80 |
| Character Affection / Date (`61*`) missing | 7 |
| Dialogue-less files in `scenes/` | 0 |

## For Players

- **Automatic:** You do not need to download this repository. `GardenSandbox` fetches missing `{sceneId}.bin` files when you open an episode and caches them in `<GameFolder>\cache\episode_scenes\`.
- **Manual:** Copy files from `scenes/` into `<GameFolder>\cache\episode_scenes\`.

> **Fix note (Part 2 Ch. 1 Sec. 3 — `10350101`–`10351801`):** Older copies of these 18 files held a 15-line placeholder scene (`30010101`). Update to **`GardenSandbox v1.2.1+`** (`Update_GardenSandbox.bat`) — it automatically verifies and replaces outdated cached `.bin` files against `scenes_sha256.txt` on startup.

## How to Contribute

Missing scenes are mostly `40*` Character Stories and `50*` Memory Stories. If you have unlocked any of them in the official game, choose the method that matches your device.

### 1. PC — `Sync_Account_Scenes.bat` (recommended)

1. Run `Play_GardenSandbox.bat` once so `cache\device_id.txt` exists.
2. Run `Sync_Account_Scenes.bat` in your game folder.
3. Type `y` when asked to read your local EROLABS session token from Windows Registry (read locally only; never saved, logged, or uploaded).
4. Upload the `.bin` files copied into `<GameFolder>\scenes_to_upload\`.

### 2. Android — Shizuku + ZArchiver (no root)

Android 11+ restricts `Android/data/` unless you pair Shizuku with ZArchiver.

1. **Install Shizuku and ZArchiver** from the Play Store.
2. **Start Shizuku** via Wireless Debugging — follow this [Shizuku setup tutorial (YouTube)](https://www.youtube.com/watch?v=-70jGJSMy7U).
3. **Grant ZArchiver access to Shizuku:** open ZArchiver → `Settings` → `ROOT` → `Type of root access` → choose **`Shizuku`**.
4. **Open the game cache folder:**
   ```
   Android/data/com.erolabs.kms.muvluvgg/files/com.Tivadar.Best.HTTP.v3/LocalCache/Content/
   ```
5. **Read any missing episodes** in the official Android game first so their cache files are written to that folder.
6. **Compress the `Content` folder** (long-press `Content` → `Compress` → `Compress to Content.zip` in a normal folder like `Download/`).
7. **Upload `Content.zip`** to the [Google Drive `scenes_to_upload` folder](https://drive.google.com/drive/folders/1qGgQljhiILd7FtuLAcAHFyiS4dV-lB4G?usp=sharing). Note which filenames you want checked — the hashed cache files are matched and converted into `{sceneId}.bin` automatically on our end.

> **Shortcut for older Android (11–12 / some OEM ROMs):** In ZArchiver, some devices let you rename `Android/data` to `data_`, copy or zip `Content/`, and **immediately rename `data_` back to `data`**. On Android 13–16 where that is blocked, use Shizuku above.

### 3. PC — BestHTTP cache (manual)

The official PC cache stores hashed `content.cache` files rather than `{sceneId}.bin` filenames:

`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`

1. Read the episode in the official game.
2. Run `Play_GardenSandbox.bat` once so `GardenSandbox` converts cached entries into `<GameFolder>\cache\episode_scenes\{sceneId}.bin`.
3. Check which files appear in [MISSING_SCENES.md](MISSING_SCENES.md) and upload them.

## Where to Upload

| Method | Best for | Steps |
|---|---|---|
| [Google Drive `scenes_to_upload`](https://drive.google.com/drive/folders/1qGgQljhiILd7FtuLAcAHFyiS4dV-lB4G?usp=sharing) | Anyone (no GitHub account needed) | Drag and drop `.bin` files or Android `Content.zip` |
| GitHub Pull Request | Contributors with Git | Fork this repo, place valid `{sceneId}.bin` files in `scenes/`, open a PR |

> **Safety:** Never upload `cache\device_id.txt`, `Cookies\`, `.mlgg_session.json`, `.env`, or `private_save.json`. Upload only `{sceneId}.bin` files or the Android BestHTTP `Content/` cache.
