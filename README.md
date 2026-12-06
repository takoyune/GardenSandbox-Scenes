# GardenSandbox-Scenes

**Language:** **English** | [Bahasa Indonesia](README.id.md)

Community episode script (`.bin`) repository for **[GardenSandbox](https://github.com/takoyune/GardenSandbox)**.

- **Available scenes:** `1,071` `.bin` files in `scenes/` (of `1,275` total)
- **Missing scenes:** See [MISSING_SCENES.md](MISSING_SCENES.md) (`204` remaining Memory / Special Memory scenes)

## Where These Files Go (Players)
- **Automatic:** You do **not** need to download this repo manually. `GardenSandbox` downloads missing `{sceneId}.bin` files automatically when you open an episode in-game and saves them into `<GameFolder>\cache\episode_scenes\`.
- **Manual:** If you download this repo yourself, copy the `.bin` files from `scenes/` into `<GameFolder>\cache\episode_scenes\`.

## How to Contribute Missing `.bin` Files

### Option 1 (Recommended): `Sync_Account_Scenes.bat`
1. Make sure you have run `Play_GardenSandbox.bat` at least once (so `cache\device_id.txt` is saved).
2. Run **`Sync_Account_Scenes.bat`** in your game folder and type **`y`** when asked for permission to read your local EROLABS session token from Windows Registry (used only on your PC — never saved, logged, or uploaded).
3. It downloads any unlocked `.bin` scenes from your account and automatically copies scenes missing from this repo into **`<GameFolder>\scenes_to_upload\`**.
4. **Upload your `.bin` files** using either way:
   - **Easy way (No GitHub PR needed):** Drag & drop the `.bin` files from `scenes_to_upload\` directly into the shared **[Google Drive `scenes_to_upload` folder](https://drive.google.com/drive/folders/1AEh9rRtPsrD0MssdU6uVfRya6K45nFRO)**.
   - **GitHub Pull Request:** Fork this repository, copy the `.bin` files from `scenes_to_upload\` into `scenes/`, and open a **Pull Request**.

### Option 2: From BestHTTP In-Game Cache
The official game's BestHTTP folder (`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`) stores hashed `content.cache` files, **not** `.bin` filenames:
1. Read the episode in the official game, then run `Play_GardenSandbox.bat` once.
2. `GardenSandbox` converts those cached episodes into **`<GameFolder>\cache\episode_scenes\{sceneId}.bin`**.
3. Check if any of your `{sceneId}.bin` files are listed in [MISSING_SCENES.md](MISSING_SCENES.md) (`40*` and `50*`), copy them into `scenes/`, and open a **Pull Request**.

> **Safety:** **Never** upload `cache\device_id.txt`, `Cookies\`, `.mlgg_session.json`, `.env`, or `private_save.json` — only `{sceneId}.bin` files!
