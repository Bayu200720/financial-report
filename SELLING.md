# Skenario menjual My Financial Report (berlisensi)

Dokumen kerja untuk menjual aplikasi ini sebagai produk digital berlisensi, misalnya di link.id.
Ringkas: **jual sebagai paket “template + kode sumber” dengan lisensi komersial terbatas**, bukan sebagai SaaS siap pakai — sampai blocker teknis di bagian 6 selesai.

---

## 1. Posisi produk

| Aspek | Keputusan |
| --- | --- |
| Kategori | Template aplikasi keuangan pribadi (web HTML satu file + sumber Android Kotlin) |
| Pembeli utama | Freelancer/agensi kecil yang butuh basis aplikasi keuangan, pemilik usaha kecil, pengguna teknis |
| Pembeda | Akuntansi akrual seimbang (neraca + laba rugi + perubahan ekuitas), auto-catat uang masuk dari notifikasi bank (Android), OCR struk, impor mutasi PDF/CSV, dua bahasa |
| Bukan | SaaS multi-tenant, aplikasi pajak/SAK, pengganti pembukuan akuntan |

Yang **tidak** boleh diklaim di halaman jual sampai diperbaiki: “100% offline”, “siap Play Store”, “sinkron antar perangkat”, “NFC”, “enkripsi data”.

---

## 2. Model lisensi (pilih satu, jangan campur)

| Kode | Nama | Hak | Harga jual (IDR) |
| --- | --- | --- | --- |
| P | Personal | Pakai untuk diri sendiri, 1 orang, boleh modifikasi, tidak boleh dijual ulang | 149.000 |
| B | Bisnis Tunggal | Pakai untuk 1 badan usaha/1 produk internal, tim ≤ 5 orang, boleh modifikasi | 449.000 |
| E | Extended / White-label | Boleh rebranding dan dijual sebagai bagian produk lain, **bukan** menjual ulang kode sumbernya | 1.499.000 |
| S | Langganan Pendamping | Update + panduan + prioritas tanya (bulanan, opsional) | 29.000/bulan |

Aturan yang harus ada di semua tier:
- Lisensi **perpetual** untuk versi yang dibeli; update hanya selama langganan aktif.
- **Larangan**: menjual/membagikan ulang kode sumber, menjadikannya template berbayar kompetitor, atau mengklaim sebagai karya sendiri.
- **Boleh**: modifikasi, rebranding (tier E), hosting sendiri, dipakai untuk klien (tier B/E, 1 klien per lisensi).
- Tidak ada jaminan hasil akuntansi/pajak; pengguna tetap bertanggung jawab atas kebenaran data.
- Dukungan: 7 hari setelah pembelian, via chat, jam kerja; bug reproduksi diperbaiki, permintaan fitur tidak termasuk.

Template legal siap pakai: `LICENSE-COMMERCIAL.md` (isi nama penjual, kontak, tanggal).

---

## 3. Paket yang dikirim ke pembeli

Satu ZIP `my-financial-report-v1.0.zip`:

```
web/
  financial-ledger.html      aplikasi utama
  log.html                   riwayat uang masuk
  income-parser.html         penguji parser
  index.html                 redirect ke aplikasi
  THIRD-PARTY-NOTICES.md
android/                     proyek Android Studio (Gradle + assets)
docs/
  PRD.md
  README-BUILD.md
  PANDUAN-PAKAI.md           cara buka, cara backup, batasan
  LICENSE-COMMERCIAL.md
  LISENSI-PIHAK-KETIGA.md
```

Jangan sertakan: `.git/`, `.vercel/`, `PRD ... .docx` mentah, file backup `financial-ledger-backup*.html`, kunci/keystore, data pribadi.

Checklist sebelum zip:
- `financial-ledger.html` hasil build terbaru (samakan dengan `android/app/src/main/assets/`).
- Tidak ada `console.log` debug yang berisik, tidak ada token/secret.
- Versi dicantumkan di PRD + nama file ZIP (semver).

---

## 4. Alur jual di link.id

1. Buat produk digital bertipe “file”, unggah ZIP, aktifkan pengiriman otomatis/email setelah pembayaran.
2. Halaman produk memuat: 6 screenshot (Home, Reports, modal edit, impor PDF, dark mode, parser), 1 video 60–90 detik, daftar fitur, batasan jujur, tabel lisensi, FAQ, dan tombol “Beli lisensi”.
3. Cantumkan versi + tanggal update terakhir agar pembeli tahu ini produk yang dirawat.
4. Setelah bayar: email berisi link unduh (kadaluarsa 7 hari) + instruksi aktivasi lisensi (nama pembeli di file lisensi).
5. Kebijakan refund: 3 hari, hanya jika file tidak dapat dipakai dan tidak bisa diperbaiki; bukan “berubah pikiran”.
6. Simpan catatan penjualan (nama, tier, tanggal) — dipakai saat pembeli minta update.

Target realistis 30 hari pertama: 3–8 penjualan tier P, 1–3 tier B pada traffic organik + 2 unggahan komunitas (grup pembukuan UMKM, komunitas no-code).

---

## 5. Materi jual (copy siap pakai)

**Judul:** Template Aplikasi Keuangan Pribadi — Neraca Seimbang, OCR Struk, Impor Mutasi PDF

**Subjudul:** Satu file HTML + sumber Android. Akuntansi akrual benar (laba rugi, neraca, perubahan ekuitas), bukan sekadar catatan arus kas. Data tetap di perangkat.

**Poin fitur (5 saja, sisanya di bawah):**
1. Jurnal otomatis seimbang: setiap transaksi selalu “Balanced”.
2. Penutupan tahun otomatis ke Owner capital, tanpa transaksi penutup.
3. Auto-catat uang masuk dari notifikasi bank/e-wallet (Android, tanpa izin internet).
4. Impor mutasi dari PDF dan CSV (termasuk istilah Indonesia: aset, utang, modal).
5. Dua bahasa, mode gelap, 7 mata uang, ramah ponsel.

**Batasan (tulis terang-terangan):**
- OCR struk dan impor PDF butuh internet (pustaka diambil dari CDN).
- Data tersimpan di penyimpanan browser/HP; menghapus data situs = data hilang (belum ada backup otomatis).
- APK harus dibangun sendiri di Android Studio; belum ada APK siap instal.
- NFC belum tersedia. Belum ada sinkronisasi/akun pengguna/enkripsi.

---

## 6. Blocker yang sebaiknya dibereskan sebelum jual

| Prioritas | Item | Alasan komersial | Perkiraan |
| --- | --- | --- | --- |
| Wajib | Backup/restore seluruh data (JSON) + tombol ekspor/impor | Tanpa ini, satu “clear site data” = keluhan refund | 0,5 hari |
| Wajib | Bangun APK debug/release di Android Studio, uji di 1 ponsel | Janji “Android” harus ada buktinya | 0,5–1 hari |
| Tinggi | Bundel Tesseract + pdf.js ke dalam repo (bukan CDN) | Klaim offline jadi benar; pembeli tanpa internet tetap bisa OCR | 1 hari |
| Tinggi | Panduan pakai + video demo | Menurunkan pertanyaan purna jual | 0,5 hari |
| Sedang | Enkripsi opsional (passphrase) untuk cadangan JSON | Nilai jual privasi | 1 hari |
| Sedang | Verifikasi nama paket notifikasi bank via Logcat | Fitur auto-catat benar-benar jalan | 0,5 hari |
| Rendah | NFC native / PWA install prompt | Fitur tambahan, bukan blocker | 2–3 hari |

Selama blocker “Wajib” belum selesai, jual dengan label **Beta / Source Template** dan turunkan ekspektasi di judul.

---

## 7. Risiko hukum & kepatuhan

- **Lisensi pustaka pihak ketiga**: Tesseract.js (Apache-2.0), pdf.js (Apache-2.0), font Nunito (SIL OFL 1.1). Wajib menyertakan teks lisensi + NOTICE; lihat `THIRD-PARTY-NOTICES.md`. Jangan hapus atribusi.
- **Data pengguna**: aplikasi menyimpan data keuangan di perangkat. Cantumkan di panduan bahwa pembeli bertanggung jawab atas perangkat dan cadangannya; jangan pernah mengumpulkan data pembeli lewat aplikasi.
- **Pajak**: penjualan digital di Indonesia berpotensi dikenai PPh/PPN. Cek dengan konsultan; jangan mencantumkan klaim pajak di halaman produk.
- **Klaim akuntansi**: sebut “mengikuti pola akrual sederhana”, bukan “sesuai SAK/PSAK”.
- **Merek bank**: jangan memakai logo/atribut bank; cukup sebut nama aplikasi sebagai contoh.

---

## 8. Rencana 14 hari

| Hari | Kegiatan | Keluaran |
| --- | --- | --- |
| 1–2 | Backup/restore JSON + uji | Fitur wajib selesai |
| 3 | Build APK, uji di ponsel | APK + catatan build |
| 4 | Bundel Tesseract/pdf.js, uji offline | OCR & PDF tanpa CDN |
| 5 | PANDUAN-PAKAI.md + LICENSE-COMMERCIAL.md final | Dokumen pembeli |
| 6 | Video 60–90 detik + 6 screenshot | Aset halaman jual |
| 7 | Susun ZIP v1.0, uji dari ZIP bersih | Paket siap unggah |
| 8 | Unggah ke link.id, harga tier P/B/E | Produk live |
| 9–14 | 2 unggahan komunitas + jawab calon pembeli | Penjualan pertama |

---

## 9. Metrik yang dipantau

- Rasio lihat → beli halaman produk (target ≥ 2%).
- Refund rate (target < 5%).
- Pertanyaan purna jual per penjualan (target ≤ 1; kalau lebih, panduan kurang jelas).
- Waktu perbaikan bug kritis (target ≤ 3 hari).
