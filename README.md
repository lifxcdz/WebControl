# WebControl

Platform untuk memantau, menganalisis, memperbaiki, dan mem-backup banyak website dari satu dashboard.
Frontend: HTML/CSS/JS murni (ES modules, tanpa build). Backend: satu Vercel Function Node.js + Firebase (Auth, Firestore, Storage).

| Fitur | Cara kerja |
|---|---|
| Analytics, Error, Performance | **SDK JavaScript** (`/sdk/webcontrol.js`) di website Anda mengirim data nyata ke `/api/collect` |
| Backup, Restore, File Manager | **Agent** Node.js (`/agent/webcontrol-agent.js`) di server website Anda, dipanggil backend dengan permintaan bertanda tangan HMAC |
| Uptime & tautan rusak | Cron memeriksa domain website dari sisi server |
| AI Assistant | Anthropic atau API kompatibel OpenAI, dikonfigurasi lewat env. AI tidak pernah mengubah file tanpa persetujuan Anda |

Secret Key hanya ditampilkan sekali saat dibuat/diputar, disimpan terenkripsi (AES-256-GCM), dan tidak pernah dikirim ke frontend atau SDK.

## 1. Siapkan Firebase
1. Buat project di <https://console.firebase.google.com>.
2. **Authentication** → aktifkan *Email/Password*.
3. **Firestore Database** → buat database (mode produksi).
4. **Storage** → aktifkan (butuh paket Blaze untuk bucket baru).
5. **Project settings → General → Your apps** → tambah Web app, salin `apiKey`, `authDomain`, `projectId`, `appId`.
6. **Project settings → Service accounts → Generate new private key** → untuk `FIREBASE_*` di bawah.
7. Terapkan aturan keamanan dan indeks:
   ```bash
   npm i -g firebase-tools && firebase login
   firebase use <project-id>
   firebase deploy --only firestore:rules,firestore:indexes,storage
   ```
   Aturan menolak semua akses klien; seluruh tulis lewat server.
8. Authentication → Settings → *Authorized domains*: tambahkan domain Vercel Anda.

## 2. Variabel environment
Salin `.env.example` dan isi. Yang wajib:

- `APP_URL` – URL publik, mis. `https://webcontrol.vercel.app`
- `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`, `FIREBASE_STORAGE_BUCKET`
- `FIREBASE_WEB_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_APP_ID`
- `ENCRYPTION_KEY` – 32 byte acak: `node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"`. **Jangan hilang/berubah**, kalau tidak Secret Key tersimpan tidak bisa dibaca.
- `CRON_SECRET` – string acak panjang.
- Opsional AI: `AI_PROVIDER` (`anthropic`/`openai`), `AI_API_KEY`, `AI_MODEL`, `AI_BASE_URL`.

## 3. Deploy ke Vercel
```bash
npm i -g vercel
vercel link
# masukkan semua env (Production): vercel env add NAMA
vercel --prod
```
`vercel.json` sudah memuat header keamanan (CSP), cron, dan routing API. Setelah deploy: buka `APP_URL`, daftar, verifikasi email, tambahkan website.

**Cron.** Ada 4 cron harian (`monitor`, `backups`, `crawl`, `maintenance`) yang dipanggil Vercel dengan `Authorization: Bearer $CRON_SECRET`. Paket Hobby hanya mengizinkan cron harian, jadi uptime dicek sehari sekali. Untuk interval rapat, panggil `GET /api/cron/monitor` dari layanan pinger eksternal (header `Authorization: Bearer <CRON_SECRET>`) atau gunakan paket Pro.

## 4. Pasang di website
Lihat [docs/SDK.md](docs/SDK.md) (analytics/error/performa) dan [docs/AGENT.md](docs/AGENT.md) (backup/file manager).

## 5. Pengembangan lokal
```bash
npm install
npm test                       # 34 tes (in-memory Firebase palsu)
npm run check                  # sintaks seluruh berkas + tes
WEBCONTROL_FAKE=1 npm run dev  # tanpa Firebase: data di memori, login tanpa password
```
Mode FAKE menolak berjalan di produksi. Untuk menguji dengan Firebase sungguhan, isi `.env` lalu `npm run dev`.

## Keamanan singkat
- Semua rute memeriksa kepemilikan/keanggotaan website; peran `owner`/`editor`/`viewer`.
- Sesi server dapat dicabut; 2FA TOTP + 8 kode pemulihan. Aksi sensitif (restore, hapus website/akun, putar secret, buat API key, matikan 2FA) meminta kode 2FA bila aktif.
- API key bersifat baca-saja dan dibatasi pada website tertentu (hanya hash disimpan).
- Ingest `/api/collect` memvalidasi Site ID dan Origin, tanpa cookie, menghormati Do-Not-Track.
- Agent: tanda tangan HMAC + anti-replay, jalur dibatasi (tanpa symlink keluar root, `.env`/kunci/`.git` ditolak), restore memverifikasi checksum dan tidak menimpa file sensitif.
- Pengambilan URL dari server (uptime, crawl) memakai pelindung SSRF.

## Batasan yang perlu diketahui
- Agent ditulis dalam Node.js ≥ 18. Untuk hosting PHP/WordPress tanpa Node, agent setara perlu dibuat (protokolnya di `docs/AGENT.md`); SDK tetap berfungsi di semua jenis website.
- 2FA: pendaftaran memakai kunci manual (tanpa kode QR).
- INP dihitung sebagai pendekatan dari event interaksi.
- Transfer file lewat File Manager dibatasi 3 MB per file; backup besar diunggah langsung agent → Storage.
- Statistik geografi memakai header negara dari platform (Vercel `x-vercel-ip-country`/Cloudflare).
