# Schedule Management

Ruang kerja pribadi untuk pekerjaan, brief, keuangan, dan jadwal. Satu file HTML tanpa dependensi build.

## Menjalankan
Buka `index.html` di browser, atau deploy sebagai situs statis (Netlify, GitHub Pages, Cloudflare Pages).

## Data
Data disimpan di localStorage browser, per alamat web dan per browser.

## Sinkron antar perangkat (Firebase)

Aplikasi masuk dengan akun Google dan menyimpan data di Firestore (`users/<uid>/...`), sehingga HP dan laptop memakai data yang sama.

Pengaturan satu kali di Firebase Console:

1. **Authentication → Sign-in method → Google**: aktifkan.
2. **Authentication → Settings → Authorized domains**: tambahkan alamat situs (misalnya `nama-anda.vercel.app`).
3. **Firestore Database**: buat database, lalu tempel isi `firestore.rules` di tab **Rules** dan klik **Publish**.

Data lama di browser dipindahkan otomatis ke akun saat pertama kali masuk. `firebaseConfig` adalah pengenal publik, bukan rahasia; yang melindungi data adalah aturan di `firestore.rules`.
