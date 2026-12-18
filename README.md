# Ghost Report Waste (Web)

Web report waste PBB Mall Puri, struktur dan alur sama seperti resmi
`waste-pbb.pages.dev`, gaya Ghost navy/cyan, **tanpa video buang**
(versi WH outlet). Satu file `index.html`, tanpa build step, siap deploy
ke Vercel (project `ghost-waste`).

## Struktur layar (sama resmi)

1. **Kamera** — header `WASTE · PBB MALLPURI`, chip Kamus / Cek / Riwayat
   dengan badge, viewfinder kamera belakang otomatis menyala, kotak
   panduan "Timbangan + barang harus masuk kotak", tombol Kamera HP,
   shutter bulat. Kalau izin kamera browser ditolak, pakai Kamera HP
   (kamera bawaan HP lewat input file, orientasi EXIF diluruskan).
2. **Catat waste** — sesudah jepret: Ulang foto, preview, **Jenis**
   (WASTE / SISA DISPLAY buka mulai 21:45 / FRESH TERIMINGAN), kelompok
   WASTE (Sayur / Frozen-protein / Menu jadi / Lainnya), **Nama barang
   wajib ketuk dari daftar** (cari nama/kode/deskripsi + sinonim bahasa
   outlet, urut tersering dicatat, maks 60 tampil), tujuan sisa display
   tampil otomatis (Trimmingan / Ke pho / Waste tanpa video), **Alasan**
   9 pilihan resmi, kotak Isi pack kurang (CK) dengan selisih otomatis,
   **Jumlah wajib** dengan satuan mengikuti barang (pcs/g/ml), catatan,
   tombol SIMPAN (aktif hanya kalau lengkap) + pop-up konfirmasi Oke/Batal.
3. **Riwayat waste** — filter tanggal, cari barang/kode/alasan, tombol
   Semua, ringkasan, daftar per tanggal dengan thumbnail dan status
   `menunggu kirim` / `masuk form`, mode **Pilih** untuk unduh foto,
   foto terhapus dari HP setelah 30 hari, Ekspor CSV / Share ke Sheet.
4. **Cek waste** — catatan belum dicek, Setujui per catatan atau
   SETUJUI SEMUA, Muat ulang.
5. **Usulan kamus (owner)** — usulkan barang yang tidak ketemu di daftar,
   setujui untuk memasukkannya ke daftar Lainnya, atau tolak.

Yang diganti dari resmi: **Video buang dihapus** — sisa display bertujuan
Waste langsung tersimpan tanpa rekam video. Tidak ada pairing/token dan
tidak terhubung ke server/sheet resmi; data lokal di browser HP pemakai.

## Daftar barang

Lengkap dari data publik resmi outlet PBB Mall Puri
(`items_PBB.MALLPURI.json` + `menu_PBB.MALLPURI.json` di
waste-pbb.pages.dev), tertanam di `index.html`:

- **187** SKU bahan WASTE (Sayur 32, Frozen/protein 47, Lainnya 108)
- **39** menu SISA DISPLAY (1 menu diskontinu tidak tampil, sama resmi)
- **5** menu FRESH TERIMINGAN
- **211** menu jadi Quinos

Total **442 baris barang / 437 kode unik**. Contoh: BO QUAN SA
`PBB-GRG-023`, GA LUI `PBB-GRG-025`, NEM NUONG `PBB-GRG-020` ada di
Sisa Display dan Fresh Terimingan.

## Data

Semua catatan dan foto tersimpan lokal di `localStorage` browser HP yang
memakai web ini. Foto dikompres otomatis sampai sekitar 90 KB per foto
supaya penyimpanan (sekitar 5 MB) tidak cepat penuh. Tidak ada
server/database: tiap HP punya datanya sendiri, dan menghapus data
browser akan menghapus catatan. Ekspor CSV berkala untuk cadangan dan
untuk dimasukkan ke Sheet. Sinkron otomatis ke Google Sheet belum ada;
kalau nanti mau, perlu alamat sheet/webhook.

## Deploy ke Vercel

Repo `rianaryandi/report-waste-web` terhubung ke project Vercel
`ghost-waste`: push ke `main` otomatis redeploy. Framework Preset Other,
Build Command dan Output Directory kosong. HTTPS Vercel wajib buat
kamera browser. `vercel.json` sudah disiapkan (cleanUrls + cache
revalidate supaya update langsung kebaca HP).
