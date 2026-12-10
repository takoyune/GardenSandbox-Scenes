# GardenSandbox-Scenes

**Bahasa:** [English](README.md) | **Bahasa Indonesia**

Repositori komunitas file script episode (`.bin`) untuk **[GardenSandbox](https://github.com/takoyune/GardenSandbox)**.

- **Scene tersedia:** `1,087` file `.bin` di folder `scenes/` (dari total `1,283`)
- **Scene yang masih kurang:** Lihat [MISSING_SCENES.md](MISSING_SCENES.md) (`196` scene Memory / Special Memory tersisa)

## Tempat File Ini Disimpan (Pemain)
- **Otomatis:** Kamu **tidak** perlu mengunduh repo ini secara manual. `GardenSandbox` otomatis mengunduh `{sceneId}.bin` yang kurang saat kamu membuka episode di game dan menyimpannya ke `<GameFolder>\cache\episode_scenes\`.
- **Manual:** Jika kamu mengunduh repo ini sendiri, salin file `.bin` dari folder `scenes/` ke `<GameFolder>\cache\episode_scenes\`.

## Cara Ikut Menyumbang File `.bin`

### Cara 1 (Direkomendasikan): `Sync_Account_Scenes.bat`
1. Pastikan kamu sudah menjalankan `Play_GardenSandbox.bat` minimal sekali (supaya `cache\device_id.txt` tersimpan).
2. Jalankan **`Sync_Account_Scenes.bat`** di folder game lalu ketik **`y`** saat diminta izin membaca token sesi EROLABS lokal dari Windows Registry (hanya dipakai di PC kamu sendiri — tidak disimpan, dicatat, atau dikirim ke mana-mana).
3. Tool ini akan mengunduh semua `.bin` yang sudah terbuka di akunmu dan otomatis menyalin file yang belum ada di repo ini ke **`<GameFolder>\scenes_to_upload\`**.
4. **Upload file `.bin` kamu** dengan salah satu cara berikut:
   - **Cara mudah (Tanpa GitHub PR):** Drag & drop file `.bin` dari `scenes_to_upload\` langsung ke **[folder Google Drive `scenes_to_upload`](https://drive.google.com/drive/folders/1AEh9rRtPsrD0MssdU6uVfRya6K45nFRO)**.
   - **GitHub Pull Request:** Fork repositori ini, salin file `.bin` dari `scenes_to_upload\` ke folder `scenes/`, lalu buat **Pull Request**.

### Cara 2: Dari Cache BestHTTP In-Game
Folder BestHTTP milik game resmi (`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`) menyimpan file hash `content.cache`, **bukan** file `.bin`:
1. Baca episode tersebut di game resmi, lalu jalankan `Play_GardenSandbox.bat` sekali.
2. `GardenSandbox` otomatis mengubah cache tersebut menjadi **`<GameFolder>\cache\episode_scenes\{sceneId}.bin`**.
3. Cek apakah file `{sceneId}.bin` milikmu ada di daftar [MISSING_SCENES.md](MISSING_SCENES.md) (`40*` dan `50*`), salin ke folder `scenes/`, lalu buat **Pull Request**.

> **Keamanan:** **Jangan pernah** upload `cache\device_id.txt`, `Cookies\`, `.mlgg_session.json`, `.env`, atau `private_save.json` — hanya file `{sceneId}.bin`!
