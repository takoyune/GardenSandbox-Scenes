# GardenSandbox-Scenes

[English](README.md) | Bahasa Indonesia

Arsip komunitas file script episode (`.bin`) untuk [GardenSandbox](https://github.com/takoyune/GardenSandbox).

## Status

| Metrik | Jumlah |
|---|---:|
| Scene valid di `scenes/` | 1.193 / 1.331 (89,6%) |
| Arsip JP mentah di `scenes-jp/` | 29 (SHA-256: `scenes_jp_sha256.txt`) |
| Terjemahan fan dari JP di `scenes/` ([TRANSLATED_SCENES.md](TRANSLATED_SCENES.md)) | 4 |
| Scene kurang ([MISSING_SCENES.md](MISSING_SCENES.md)) | 138 |
| Event Story (`20*`) kurang | 20 |
| Character Story (`40*`) kurang | 28 |
| Memory Story (`50*`) kurang | 82 |
| Character Affection / Date (`61*`) kurang | 8 |
| File tanpa dialog di `scenes/` | 0 |

## Untuk Pemain

- **Otomatis:** Kamu tidak perlu mengunduh repo ini. `GardenSandbox` mengunduh `{sceneId}.bin` yang kurang saat episode dibuka dan menyimpannya ke `<GameFolder>\cache\episode_scenes\`.
- **Manual:** Salin file dari `scenes/` ke `<GameFolder>\cache\episode_scenes\`.

> **Catatan perbaikan (Part 2 Ch. 1 Sec. 3 — `10350101`–`10351801`):** Versi lama dari 18 file ini sempat berisi scene placeholder 15 baris (`30010101`). Cukup update ke **`GardenSandbox v1.2.1+`** (`Update_GardenSandbox.bat`) — file `.bin` lama di cache akan otomatis diverifikasi dan diganti saat startup melalui `scenes_sha256.txt`.

## Cara Berkontribusi

Scene yang masih kurang sebagian besar berupa `40*` Character Story dan `50*` Memory Story. Pilih cara yang sesuai dengan perangkatmu.

### 1. PC — `Sync_Account_Scenes.bat` (direkomendasikan)

1. Jalankan `Play_GardenSandbox.bat` minimal sekali agar `cache\device_id.txt` tersimpan.
2. Jalankan `Sync_Account_Scenes.bat` di folder game.
3. Ketik `y` saat diminta izin membaca token sesi EROLABS lokal dari Windows Registry (hanya dipakai lokal; tidak disimpan, dicatat, atau diunggah).
4. Upload file `.bin` yang disalin ke `<GameFolder>\scenes_to_upload\`.

### 2. Android — Shizuku + ZArchiver (tanpa root)

Android 11+ membatasi akses ke `Android/data/`, jadi pakai Shizuku bersama ZArchiver.

1. **Install Shizuku dan ZArchiver** dari Play Store.
2. **Jalankan Shizuku** lewat Wireless Debugging — ikuti [tutorial Shizuku ini (YouTube)](https://www.youtube.com/watch?v=-70jGJSMy7U).
3. **Aktifkan Shizuku di ZArchiver:** buka ZArchiver → `Settings` → `ROOT` → `Type of root access` → pilih **`Shizuku`**.
4. **Buka folder cache game:**
   ```
   Android/data/com.erolabs.kms.muvluvgg/files/com.Tivadar.Best.HTTP.v3/LocalCache/Content/
   ```
5. **Baca episode yang belum ada** di game Android resmi terlebih dahulu agar file cache tersimpan di folder tersebut.
6. **Compress folder `Content`** (tekan lama `Content` → `Compress` → simpan sebagai `Content.zip` di folder biasa seperti `Download/`).
7. **Upload `Content.zip`** ke [folder Google Drive `scenes_to_upload`](https://drive.google.com/drive/folders/1qGgQljhiILd7FtuLAcAHFyiS4dV-lB4G?usp=sharing). File cache di dalamnya akan dicocokkan dan dikonversi menjadi `{sceneId}.bin` secara otomatis di sisi kami.

> **Trik cepat untuk Android lama (11–12 / beberapa ROM):** Di ZArchiver, sebagian HP bisa me-rename `Android/data` menjadi `data_`, salin atau compress `Content/`, lalu **segera rename `data_` kembali ke `data`**. Di Android 13–16 yang memblokir trik ini, gunakan cara Shizuku di atas.

### 3. PC — Cache BestHTTP (manual)

Cache resmi di PC menyimpan file hash `content.cache`, bukan `{sceneId}.bin`:

`%USERPROFILE%\AppData\LocalLow\KMS\マブラヴ・ガールズガーデン\com.Tivadar.Best.HTTP.v3\LocalCache\Content\`

1. Baca episode tersebut di game resmi.
2. Jalankan `Play_GardenSandbox.bat` sekali agar `GardenSandbox` mengonversi cache menjadi `<GameFolder>\cache\episode_scenes\{sceneId}.bin`.
3. Cek file yang tercantum di [MISSING_SCENES.md](MISSING_SCENES.md) lalu upload.

## Tempat Upload

| Cara | Cocok untuk | Langkah |
|---|---|---|
| [Google Drive `scenes_to_upload`](https://drive.google.com/drive/folders/1qGgQljhiILd7FtuLAcAHFyiS4dV-lB4G?usp=sharing) | Semua orang (tanpa akun GitHub) | Drag & drop file `.bin` atau `Content.zip` Android |
| GitHub Pull Request | Kontributor Git | Fork repo ini, taruh file `{sceneId}.bin` valid di `scenes/`, lalu buat PR |

> **Keamanan:** Jangan pernah upload `cache\device_id.txt`, `Cookies\`, `.mlgg_session.json`, `.env`, atau `private_save.json`. Upload hanya file `{sceneId}.bin` atau folder cache BestHTTP `Content/` Android.
