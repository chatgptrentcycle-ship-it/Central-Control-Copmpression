# SUPER DEWA v3.0 — Siap Upload GitHub Pages & Tersambung Firebase

Database Firebase Realtime Database Anda sudah tertanam otomatis di dalam `index.html`:
- **Firebase RTDB URL:** `https://compression-comando-default-rtdb.asia-southeast1.firebasedatabase.app`

## Cara Upload ke GitHub Pages
1. Buat repository **Public** di GitHub (contoh: `super-dewa`).
2. Upload `index.html` ke root repository.
3. Buka **Settings -> Pages**, pilih **Deploy from a branch** -> `main` -> `/ (root)` -> **Save**.
4. Pastikan di Firebase Console -> **Realtime Database -> Rules**, isi aturan dari `firebase-rules.json` sudah di-**Publish**.
5. Buka web GitHub Pages Anda, klik ikon **GH•FB** di sudut kanan atas untuk menyimpan tautan GitHub Pages Anda dan menyalin **Link Kombinasi (GitHub + Firebase)**.
